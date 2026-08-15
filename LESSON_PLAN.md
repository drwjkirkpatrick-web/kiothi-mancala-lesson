# Kiothi — Lesson Plan: Building a Mancala Game with Code

## A 6-Session Curriculum for Ages 10–17

---

## Course Overview

Students build and explore **Kiothi**, a traditional mancala game of the Meru people of Mount Kenya. This is the third game in a progression that begins with Shisima (minimax basics) and Giuthi (heuristic evaluation, relay sowing). Kiothi introduces **pre-game setup strategy, nki capture-protection state tracking, and chain captures** — making it the most complex game in the series so far and the deepest test of how AI handles richer game state.

| Field | Detail |
|-------|--------|
| **Game** | Kiothi (traditional mancala of the Meru people, Kenya) |
| **Subject** | Computer Science / Coding / AI |
| **Ages** | 10–17 (middle and high school) |
| **Duration** | 6 sessions × 90 minutes |
| **Prerequisites** | Completed Shisima and Giuthi lessons (or understands minimax, heuristic evaluation, and relay sowing) |
| **Language** | HTML + CSS + JavaScript (single file, runs in any browser) |
| **Materials** | Computer with text editor and browser; egg cartons or cups and 60 seeds/beans per pair |
| **Skills Taught** | State tracking beyond the board, pre-game phase design, chain-capture algorithms, heuristic AI for larger search spaces, cultural context |

### What Students Will Learn

| Concept | Shisima (prereq) | Giuthi (prereq) | Kiothi (this course) |
|---------|-------------------|-----------------|----------------------|
| Board size | 9 positions | 2×6 pits (12) | **2×10 pits (20)** |
| Seeds per player | 3 pieces | 24 seeds | **30 seeds** |
| Sowing direction | N/A (move pieces) | Player chooses CW or CCW | **Fixed CCW only** |
| Relay sowing | No | Yes, direction reverses | **Yes, same direction continues** |
| Captures | No | Yes, opposite pit | **Yes + nki protection + chain captures** |
| State tracking | Board only | Board + captures | **Board + captures + nki flags per pit** |
| Pre-game phase | No | No | **Yes — seed redistribution mini-game** |
| Game tree size | ~3,360 | ~10^15+ | **~10^20+ (larger board, more state)** |

### Prerequisites

- Completed the Shisima lesson (understands basic minimax, game trees)
- Completed the Giuthi lesson (understands heuristic evaluation, alpha-beta pruning, relay sowing)
- Familiar with JavaScript arrays, loops, functions, and objects
- Comfortable with HTML/CSS basics

---

## Learning Objectives

By the end of this unit, students will be able to:

1. **Describe** how game state can include metadata beyond the board (nki flags, phase tracking)
2. **Implement** a pre-game setup phase where players redistribute seeds freely
3. **Explain** the nki capture-protection system and how it creates strategic tradeoffs
4. **Implement** chain captures with position-dependent rules (leftmost-pit condition)
5. **Compare** fixed-direction sowing (Kiothi) vs. player-chosen direction (Giuthi)
6. **Analyze** why a larger board (20 pits) makes the search space exponentially harder for AI
7. **Modify** the heuristic evaluation function and observe how AI behavior changes
8. **Appreciate** the cultural origins of Kiothi and the Meru people's contribution to mancala games

---

## Cultural Background — Kiothi and the Meru People

### Where It Comes From

Kiothi is a mancala game played by the **Meru people** (Ameru) of **Mount Kenya** in central Kenya. The word *kiothi* means **"to place"** in Kimeru, the Meru language — referring to the act of placing seeds into pits during sowing.

### First Documentation

Kiothi was first described by the Italian anthropologist **Bernardo Bernardi** in **1959**, in his studies of the Meru people. Bernardi documented the game's unique pre-game setup phase, which distinguishes it from most other mancala variants.

### Materials and Play

- **Seeds**: Traditionally played with **nickernut seeds** (*njodthie* in Kimeru) — hard, smooth seeds from a local tree
- **Board**: A large wooden board (*boma*) with 2 rows of 10 pits, or holes dug in the ground
- **Setting**: There was a **Kiothi Club** at Meru, in the **Tharaka District**, where players gathered to compete

### The Mugwe and the Left Hand

The anthropologist **Rodney Needham** described a fascinating cultural detail: the **Mugwe** — a ritual leader among the Meru — would keep his **left hand covered** while playing Kiothi. This reflects the cultural significance of the left hand in Meru ritual life, where the Mugwe's blessed left hand was considered sacred. Playing a game with the left hand concealed was both a mark of the Mugwe's status and a gesture of respect for the ritual power associated with that hand.

### Connection to Other Mancala Games

Kiothi belongs to the broader mancala family and is closely related to:

- **Giuthi** (Kikuyu) — the Kikuyu people are neighbors of the Meru; the games share relay sowing and captures
- **Enkeshui** (Maasai) — another mancala variant from the region with similar mechanics
- **Bao la Kiswahili** (Swahili coast) — the most complex mancala variant, played along the East African coast

### Cultural Discussion Points (Session 1)

- **Mancala family**: Kiothi is part of one of the oldest game families in the world, played across Africa for over 1,000 years
- **Materials**: Played with seeds (njodthie) in holes dug in the ground — no special equipment needed
- **Social function**: Games like Kiothi were played at community gatherings and clubs (like the Kiothi Club at Tharaka), teaching counting, strategy, and foresight
- **Ritual significance**: The Mugwe covering his left hand shows how games were embedded in cultural and ritual life — not just entertainment
- **Math connection**: The sowing mechanic is modular arithmetic; the nki system is a form of **state memory** — tracking history of play within the game state itself

---

## What's New in Kiothi (vs. Giuthi)

These five features are the core teaching innovations of this course:

### 1. Pre-Game Setup Phase (Opening Theory Mini-Game)

Before play begins, each player picks **one** of their pits, takes **all** seeds from it, and redistributes them freely across **any** pits on the board — including the opponent's row. This creates an opening strategy mini-game:

- Spread seeds for board coverage?
- Load one pit for a big first sowing?
- Put seeds in the opponent's pits to make them nki (protected)?

After setup, all pits that still have seeds are marked **nki** (capture-protected). This means your setup choices directly determine which of your pits start the game protected.

### 2. Nki State Tracking (Per-Pit Boolean Flags)

"Nki" means a pit is **marked** — its seeds cannot be captured. After setup, all pits with seeds are nki. When a player **sows from** a pit, that pit **loses** its nki status. This creates a strategic tradeoff: sowing from a pit activates it for future play but removes its protection.

This is the first game in the progression where the state includes **metadata beyond the board** — boolean flags per pit that track the history of play. Students learn that game state is not just "where are the pieces" but "what has happened."

### 3. Chain Captures with Position-Dependent Rules

After a normal capture, if the capture happened in your **leftmost pit**, you also capture from **consecutive** non-empty, non-nki pits in the opponent's row, following the sowing direction. The chain direction depends on which player you are:

- **South's leftmost** = S0 → chain goes N0 → N1 → N2 → ...
- **North's leftmost** = N9 → chain goes S9 → S8 → S7 → ...

This is the first time students encounter a rule whose behavior **depends on position** — the same action (capture from leftmost) has different chain directions for each player.

### 4. Fixed CCW Direction (Simpler Sowing, Larger Board)

Unlike Giuthi where players choose clockwise or counterclockwise, Kiothi always sows **counterclockwise**. This simplifies the sowing code (one path, no direction choice, no direction reversal on relay) — but the board is larger (20 pits vs 12), so the search space is bigger.

### 5. Larger Search Space (2×10 vs 2×6)

Kiothi's board has 20 pits vs Giuthi's 12, and the nki tracking adds state complexity. The branching factor is ~9 moves per turn (vs ~8–12 in Giuthi), but the state space is much larger because nki flags multiply the number of distinct positions. This makes deeper search even harder and reinforces why heuristics matter.

---

## Session-by-Session Plan

---

### Session 1: Play Kiothi + Understand the Rules (90 min)

**Goal**: Students can play Kiothi correctly, including the pre-game setup phase, and understand all five core mechanics.

#### Materials
- Egg cartons arranged in 2 rows × 10 cups (or paper cups in 2 rows of 10)
- 60 beads, beans, or pebbles per pair (30 per player)
- The interactive Kiothi app (open `index.html` in a browser)

#### Activities

**1. Cultural introduction (15 min)**
- Show the map of Kenya, locate the Meru region (Mount Kenya, central Kenya)
- Discuss the Meru people and the Kiothi Club at Tharaka
- Share the Rodney Needham story: the Mugwe kept his left hand covered while playing — a ritual gesture
- Explain: "Kiothi means 'to place' in Kimeru. It's played with njodthie — nickernut seeds. Today we learn a game that's been played in Kenya for generations."

**2. Learn the rules through play (50 min)**

Initial setup: 2 rows × 10 pits. Each player has 30 seeds: 6 seeds in each of the 5 rightmost pits (indices 5–9). Leftmost 5 pits start empty.

```
North (AI):  [0] [0] [0] [0] [0] [6] [6] [6] [6] [6]
South (You): [0] [0] [0] [0] [0] [6] [6] [6] [6] [6]
```

Rules to teach in order:

**Phase 1 — Setup (the opening mini-game):**
1. **Setup**: Each player takes ALL seeds from ONE of their pits and redistributes them one-by-one to ANY pits on the board (including the opponent's row). South goes first, then North.
2. **Nki marking**: After setup, every pit that has seeds is marked **nki** (protected). Nki pits cannot be captured from.
3. After both players finish setup, the play phase begins.

**Phase 2 — Play:**
4. **Sowing**: Pick up ALL seeds from one of your pits (with at least 1 seed). Sow them one-by-one **counterclockwise** — the direction is always CCW, you don't choose. The CCW path: S0→N0→N1→...→N9→S9→S8→...→S1→S0.
5. **First-lap skip**: The source pit is skipped on the first lap (it's empty). After the first lap, it can receive seeds.
6. **Nki removal**: When you sow from a pit, that pit **loses** its nki status — it's no longer protected.
7. **Relay sowing**: If your LAST seed lands in a pit that already has seeds, pick up ALL seeds from that pit and **continue sowing in the same direction** (CCW). This can chain multiple times.
8. **Capturing**: If your last seed lands in an EMPTY pit on YOUR row, AND you sowed into the opponent's row during this move, AND the opposite pit has seeds AND is not nki — you capture the opposite pit's seeds plus the last seed itself.
9. **Chain captures**: If the capture happened in your **leftmost pit** (S0 for South, N9 for North), you also capture from consecutive non-empty, non-nki pits beyond the opposite one, following the sowing direction.
10. **Game end**: When a player cannot make a legal move (all their pits empty), the opponent captures all remaining seeds on the board. Most seeds wins.

Play in pairs. After 2–3 games, switch partners. Encourage students to experiment with different setup strategies.

**3. Identify the mechanics (15 min)**

Ask students to categorize each rule:
- **Setup rules** (redistribution, nki marking)
- **Sowing rules** (CCW path, relay, first-lap skip)
- **Capture rules** (conditions, nki protection, chain captures)
- **Ending rules** (can't move → opponent takes all)

Have them write the rules in their own words and compare with the app.

**4. Reflection (10 min)**
- "How is Kiothi different from Giuthi?" (Setup phase, nki protection, fixed direction, chain captures, bigger board)
- "Which rule was hardest to understand?" (Usually chain captures or nki rules)
- "What setup strategy worked best?" (Open discussion — spreading seeds vs. concentrating them)

#### Assessment
- Students can correctly execute a setup phase redistribution
- Students can identify when a capture is legal (checking nki status)
- Students can explain what happens to nki when you sow from a pit

---

### Session 2: Game State & the Setup Phase (90 min)

**Goal**: Students understand how Kiothi's state is represented in code — especially the nki flags and phase tracking — and how the pre-game setup phase works algorithmically.

#### Activities

**1. Game state representation (20 min)**

Show how Kiothi's state is stored (Section 1, `createGame()`):
```javascript
game = {
  south: [0, 0, 0, 0, 0, 6, 6, 6, 6, 6],  // Player 1's pits
  north: [0, 0, 0, 0, 0, 6, 6, 6, 6, 6],  // Player 2's pits
  nkiSouth: [false, false, ...],  // Capture-protection flags for South
  nkiNorth: [false, false, ...],  // Capture-protection flags for North
  capturedSouth: 0,
  capturedNorth: 0,
  turn: 'S',
  phase: 'setup',         // 'setup', 'play', or 'gameover'
  setupDoneSouth: false,
  setupDoneNorth: false,
  turnCount: 0,
}
```

Compare with Giuthi's state:
- Giuthi: south[], north[], captures, turn — **board + score only**
- Kiothi: adds **nkiSouth[], nkiNorth[]** (per-pit booleans) and **phase** (game phase tracking)

**Key teaching point**: The nki arrays are **metadata** — they don't show where seeds are, they track the **history** of which pits have been sown from. This is the first game where the state remembers past actions through flags, not just current positions.

**Exercise**: Give students a game state and ask them to describe what has happened so far (which pits have been sown from based on nki = false).

**2. The CCW sowing order (15 min)**

Walk through `buildSowOrder()` (Section 2). The CCW path is a single loop of 20 slots:
```javascript
// S0, N0, N1, N2, N3, N4, N5, N6, N7, N8, N9,
// S9, S8, S7, S6, S5, S4, S3, S2, S1
// (wraps back to S0)
```

**Exercise**: Have students write out the CCW sow order on paper for a 4-pit board. Compare with Giuthi — in Giuthi, there were TWO paths (CW and CCW). In Kiothi, there's only one. Why is this simpler? (No direction choice, no direction reversal on relay.)

**3. Opposite pits and leftmost pits (10 min)**

- **Opposite**: S[i] ↔ N[i] — pits directly across from each other share the same index
- **Leftmost**: South's leftmost = S0 (index 0), North's leftmost = N9 (index 9, because North faces the opposite direction)

Walk through `oppositeSlot()` and `isLeftmost()` functions. Why is North's leftmost N9 and not N0? (Because North faces South — the "leftmost" pit from North's perspective is at the opposite end.)

**4. Implementing the setup phase in code (30 min)**

Walk through the setup functions (Section 3):

1. `startSetup(g, player)` — creates a setup state object with `sourcePit`, `hand`, `distribution`
2. `selectSetupPit(g, state, row, index)` — player clicks a pit, all its seeds go into `hand`
3. `placeSetupSeed(g, state, row, index)` — player clicks any pit, one seed drops in; repeats until `hand` is empty
4. `markNkiAfterSetup(g, player)` — after setup, all pits with seeds get nki = true

**Key teaching point**: The setup phase is a **mini state machine** — it has its own state (`setupState`) that tracks which phase of setup we're in (selecting a pit vs. distributing seeds). This is the first time students see a **phase** concept in game code.

**Exercise**: Trace through a setup where South picks S7 (6 seeds) and distributes them: 1 to S0, 1 to S1, 1 to N3, 1 to N4, 1 to S8, 1 to S9. After this, what are the nki flags for South?

**5. The AI's setup heuristic (15 min)**

Walk through `aiSetupChoice()`. The AI picks the pit with the most seeds and spreads them across empty pits on its own side for board coverage. This is a simple heuristic — students can brainstorm better strategies.

**Discussion**: "What would be a smarter setup strategy?" (Putting seeds in the opponent's row to make them nki, concentrating seeds for a powerful first sowing, etc.)

#### Assessment
- Students can explain what nki arrays track and why they're needed
- Students can trace through a setup redistribution on paper
- Students can describe why the setup phase needs its own state object

---

### Session 3: Sowing & Relay (90 min)

**Goal**: Students understand the sowing algorithm, relay continuation, and nki removal during play.

#### Activities

**1. The move function structure (15 min)**

Walk through `executeMove()` (Section 4) at a high level:
1. Pick up all seeds from the source pit (`hand = pits[row][index]`, set to 0)
2. Remove nki from the source pit (it's been sown from!)
3. Find the source pit's position in the CCW sow order
4. Start from the NEXT slot, drop one seed per slot
5. Skip the source pit on the first lap only
6. If hand empties into a non-empty pit → relay (pick up, continue same direction)
7. If hand empties into an empty pit → check capture conditions

**2. The nested sowing loop (25 min)**

The sowing code uses a **nested while loop**:
- **Outer loop** (`while (hand > 0)`): handles relay laps — each relay starts a new inner loop
- **Inner loop** (`while (hand > 0)`): handles one lap of sowing — drops one seed per slot

```javascript
while (hand > 0) {           // outer: relay laps
  totalLaps++;
  while (hand > 0) {          // inner: one lap
    // drop a seed
    if (hand === 0) {
      if (pit was empty) {
        // check capture → return
      } else {
        // RELAY: pick up, break inner loop, continue outer
        hand = pits[slot.row][slot.index];
        pits[slot.row][slot.index] = 0;
        currentPos = (currentPos + 1) % totalSlots;
        break;
      }
    }
    currentPos = (currentPos + 1) % totalSlots;
  }
}
```

**Key teaching point**: Compare with Giuthi — in Giuthi, relay **reverses direction** (CW↔CCW). In Kiothi, relay **continues the same direction** (CCW). This is why the outer loop is simpler — no need to rebuild the sow order or change direction.

**3. Tracking enemy territory (10 min)**

The `sowedIntoEnemy` boolean tracks whether the sowing path crossed into the opponent's row. This is needed for capture legality. Point out the check:
```javascript
const isEnemy = (startRow === 'S' && slot.row === 'N') ||
                (startRow === 'N' && slot.row === 'S');
if (isEnemy) sowedIntoEnemy = true;
```

**Discussion**: "Why do we need to track this?" (A capture is only legal if you crossed into enemy territory during the sowing. If you only sowed on your own side, landing in an empty pit doesn't trigger a capture.)

**4. Nki removal during sowing (10 min)**

Two places where nki is removed:
1. When you start sowing from a pit: `nkiArr[startIndex] = false`
2. When you relay from a pit: `relayNki[slot.index] = false`

**Key teaching point**: Every time seeds are picked up from a pit (whether it's your starting pit or a relay pit), that pit loses nki protection. This means relay sowing can "unlock" pits for future captures — a strategic consideration.

**5. Tracing exercises (30 min)**

**Exercise A — Simple sow (no relay)**: South = [3, 0, 0, 0, 0, 6, 6, 6, 6, 6], sow from S0:
- Sow order from S0: N0, N1, N2, then hand is empty
- Last seed in N2 (enemy row, not empty originally → wait, it was empty... let's adjust)

**Exercise B — Relay**: South = [5, 0, 0, 0, 0, 6, 6, 6, 6, 6], North = [0, 0, 3, 0, 0, 0, 0, 0, 0, 0]. Sow from S0:
- Drop 1 in N0, 1 in N1, 1 in N2 (was 3, now 4). Hand empty, N2 is non-empty → RELAY!
- Pick up N2 (4 seeds), continue CCW: N3, N4, N5, N6. Hand empty.
- N6 was empty (had 0, now 1). Check capture: N6 is in enemy row, not South's row → no capture, turn over.

**Exercise C — Nki tracking**: After the relay in Exercise B, which pits lost their nki? (S0 — sown from; N2 — relayed from.)

#### Assessment
- Students can trace a simple sow on paper (no relay)
- Students can trace a relay sow and identify when nki is removed
- Students can explain why Kiothi's relay is simpler than Giuthi's (same direction, no reversal)

---

### Session 4: Captures, Nki & Chain Captures (90 min)

**Goal**: Students understand capture rules, nki protection in captures, and the position-dependent chain capture system.

#### Activities

**1. Capture condition checklist (15 min)**

A capture happens only if ALL of these are true:
1. ✅ Your last seed landed in an EMPTY pit on YOUR row (pit now has exactly 1 seed)
2. ✅ You sowed into enemy territory during this move (`sowedIntoEnemy`)
3. ✅ The opposite pit has seeds (`oppPits[opp.index] > 0`)
4. ✅ The opposite pit is NOT nki-protected (`!oppNki[opp.index]`)

If any condition fails, no capture. Have students create this checklist and verify against the code in `checkCapture()` (Section 5).

**Discussion**: "Why does nki protection exist?" (It prevents immediate captures after setup — you must first 'activate' a pit by sowing from it to remove its protection. This creates a strategic timing element.)

**2. What gets captured (10 min)**

When a capture is valid:
- Seeds from the opponent's opposite pit are captured
- The last seed itself (the one that landed in your empty pit) is also captured
- The landing pit is emptied (set to 0)
- Captured seeds go to the player's store (`capturedSouth` or `capturedNorth`)

**3. Chain captures — the leftmost rule (25 min)**

This is Kiothi's most distinctive capture feature. After a normal capture, if the landing was in your **leftmost pit**:

- **South's leftmost = S0**: opposite is N0, chain goes N0 → N1 → N2 → ... (increasing index)
- **North's leftmost = N9**: opposite is S9, chain goes S9 → S8 → S7 → ... (decreasing index)

The chain continues capturing from consecutive pits in the opponent's row until:
- A pit is empty → stop
- A pit is nki-protected → stop
- We reach the end of the row → stop

Walk through the chain capture code in `checkCapture()`:
```javascript
if (isLeftmost(landSlot.row, landSlot.index)) {
  let chainIndex = opp.index;
  const chainDir = (playerRow === 'S') ? 1 : -1;
  while (true) {
    chainIndex += chainDir;
    if (chainIndex < 0 || chainIndex >= NUM_PITS) break;
    if (oppPits[chainIndex] === 0) break;    // empty → stop
    if (oppNki[chainIndex]) break;            // nki → stop
    captured += oppPits[chainIndex];         // capture!
    oppPits[chainIndex] = 0;
  }
}
```

**Key teaching point**: The chain direction is **position-dependent** — it depends on which player is capturing and which end of the board their leftmost pit is on. This is the first time students see a rule where the **same action has different algorithmic behavior based on player identity**.

**Exercise**: Set up a chain capture scenario on the physical board:
- South's S0 is empty, North's N0=3, N1=4, N2=2 (all non-nki)
- South sows and lands in S0 (empty, on South's row, crossed enemy territory)
- What happens? (Capture N0=3, then chain: N1=4 (captured!), N2=2 (captured!), N3=0 → stop. Total: 3+4+2+1(last seed) = 10!)

**4. Nki interaction with captures (15 min)**

Nki creates two strategic layers:
1. **After setup**: all seeded pits are nki — no captures possible until pits are activated
2. **During play**: sowing from a pit removes its nki — now it can be captured from
3. **Chain captures check nki**: a chain stops at the first nki-protected pit

**Discussion**: "If you could choose, would you rather have many nki-protected pits (safe but can't be captured from) or few (risky but can capture from them)?" (Open discussion — this is the core strategic tension of Kiothi.)

**5. Game-over detection (10 min)**

Walk through `checkGameOver()` (Section 6):
- Game ends when either player has no legal moves (all pits empty)
- The player who can still move gets ALL remaining seeds on the board
- This means the game can end suddenly — one big capture can empty a player's row

**6. Code walk and verification (15 min)**

Have students set up capture scenarios in the app and verify:
- Normal capture (land in empty pit, opposite has seeds, not nki)
- Blocked capture (opposite pit is nki → no capture)
- Chain capture (land in leftmost pit, chain of non-nki pits)

#### Assessment
- Students can set up a capture scenario and verify it in the app
- Students can explain why nki protection prevents a capture
- Students can trace a chain capture and predict where it stops
- Students can explain why chain direction differs for South vs. North

---

### Session 5: AI Heuristic & Minimax for a Larger Board (90 min)

**Goal**: Students understand the heuristic evaluation function, the nki factor, and why Kiothi's larger board makes search harder.

#### Activities

**1. Why the search space is bigger (15 min)**

Compare game tree sizes:

| Game | Pits | Branching factor | Depth 3 | Depth 5 |
|------|------|-----------------|---------|---------|
| Shisima | 9 positions | ~3 | ~27 | ~243 |
| Giuthi | 12 pits (2×6) | ~8–12 | ~1,000 | ~100,000 |
| **Kiothi** | **20 pits (2×10)** | **~9** | **~729** | **~59,000** |

Plus: nki flags multiply the state space — two positions with identical seed distributions but different nki flags are **different positions**. This makes caching/transposition tables less effective.

**Exercise**: Calculate: if each node takes 1 microsecond, how long does depth 5 take? (59,000 µs ≈ 0.06 seconds — fast. But depth 7: 9^7 ≈ 4.8 million ≈ 4.8 seconds. Depth 9: 9^9 ≈ 387 million ≈ 6.5 minutes!)

**Key teaching point**: This is WHY deeper search becomes impractical. Each additional depth level multiplies the search time by the branching factor. With 20 pits and nki tracking, Kiothi's state space is far too large for complete search — we **need** heuristics.

**2. The four evaluation factors (25 min)**

Our `evaluate()` function (Section 7) uses four factors:

| Factor | What it measures | Default Weight | Why it matters |
|--------|-----------------|----------------|----------------|
| **Capture difference** | Net seeds captured (mine − theirs) | 6 | Most direct measure of winning |
| **Position (territory)** | Seeds on your side vs. theirs | 1 | More seeds = more future moves |
| **Mobility** | Number of legal moves available | 2 | More moves = more options; being stuck = losing |
| **Nki protection** | How many of your pits are still protected | 2 | Protected pits are safe from capture |

The formula: `score = (captures × w1) + (territory × w2) + (mobility × w3) + (nki × w4)`

Compare with Giuthi's evaluation: Giuthi had **four factors** too, but the fourth was "empty pits" (vulnerability). Kiothi replaces this with **nki protection** — a more nuanced factor that directly models Kiothi's unique protection mechanic.

**3. Experiment with weight sliders (20 min)**

The app has interactive sliders for each weight. Have students:

1. **Default weights**: Play a game against the AI at depth 3. Note the AI's style.
2. **Aggressive (capture=10, others=1)**: Play again. The AI should prioritize captures above all else.
3. **Defensive (nki=5, capture=1)**: Play again. The AI should try to keep pits protected. How does its play change?
4. **Mobile (mobility=5, capture=1)**: Play again. The AI should try to keep many playable pits.

**Discussion**: "Which weight setting was hardest to beat? Why?" (No single right answer — this teaches that AI behavior emerges from parameter tuning.)

**4. Code walk: evaluate() and minimax() (20 min)**

Read through `evaluate()` together:
- The capture difference is weighted highest (6) — it's the win condition
- The nki factor counts protected pits — unique to Kiothi
- All factors are combined into a single number

Read through `minimax()` and `findBestMove()`:
- Same alpha-beta pruning as Giuthi
- `cloneGame()` creates a full deep copy (including nki arrays!) for each simulated move
- The AI considers every legal move, simulates it, then recurses

**Key teaching point**: The `cloneGame()` function must copy the nki arrays too. If it forgot to copy nki, the AI would make wrong capture predictions. This is a real bug students might encounter when modifying the code.

**5. The AI Move Explorer (10 min)**

The app shows each top-level move the AI considered, with its minimax score. Have students:
- Find a position where the AI chooses a capture move over a non-capture
- Find a position where the AI avoids a move that would remove nki from an important pit
- Verify the scores make sense relative to the weights

#### Assessment
- Students can explain what each evaluation factor measures
- Students can predict how changing the nki weight affects AI behavior
- Students can explain why nki arrays must be copied in `cloneGame()`
- Students can estimate tree sizes and explain why deeper search is expensive

---

### Session 6: Modification & Reflection (90 min)

**Goal**: Students modify the AI's behavior, the game rules, or the evaluation function and present their findings.

#### Activities

**1. Modification challenges (50 min)**

Students choose one or more challenges:

**Challenge A: New evaluation factor — Seed distribution (Intermediate)**
Add a 5th evaluation factor that rewards even seed distribution across pits. Positions where no pit has too many seeds are more flexible.
```javascript
// Hint: calculate the standard deviation of seed counts
// Lower deviation = more even = better
// Add it to evaluate() with its own weight slider
```

**Challenge B: Smarter setup AI (Advanced)**
Modify `aiSetupChoice()` to use a more sophisticated strategy:
- Put seeds in the opponent's empty pits to make them nki (denying capture opportunities)
- Concentrate seeds in a single pit for a powerful first sowing
- Compare win rates against the default AI setup

**Challenge C: Difficulty levels (Intermediate)**
Add an "Easy" mode where the AI randomly picks from its top 3 moves. Add a "Hard" mode that increases depth to 5. Add an "Expert" mode that increases depth to 7.

**Challenge D: Board size experiment (Beginner)**
Change `NUM_PITS` from 10 to 8 or 12. How does this affect:
- The branching factor and tree size?
- Game length?
- AI thinking time?
- Does the AI play better or worse with more/fewer pits?

**Challenge E: Custom heuristic (Advanced)**
Design your own evaluation function from scratch. What factors matter most in Kiothi? Consider:
- Distance of seeds from your leftmost pit (closer = more chain-capture potential)
- Number of empty pits on your side (landing zones for captures)
- Number of opponent pits that are nki vs. non-nki (how many can you capture from?)
Test your heuristic against the default one.

**Challenge F: Setup strategy analyzer (Advanced)**
Add a panel that evaluates the current setup and suggests whether to spread or concentrate seeds, based on the game state. This introduces students to **opening theory** as a concept.

**2. Code review and presentation (40 min)**

Each student/group presents:
- What they modified
- Why they chose that modification
- Results: did it make the AI better, worse, or different?
- What they learned about AI from the experience

**Discussion questions:**
- "Is a deeper search always better?" (Not necessarily — deeper search with a bad heuristic can be worse than shallow search with a good one. Also, deeper search is slower.)
- "How does nki change the strategy compared to Giuthi?" (You must time when to 'unlock' pits; protecting pits is valuable but eventually you need to sow from them.)
- "What was the most surprising thing about Kiothi's rules?" (Chain captures, setup phase, or nki timing — open discussion)
- "How does this connect to real AI like chess engines?" (Chess engines use the same minimax + heuristic approach. Kiothi's nki tracking is like chess's castling rights — state metadata that affects decisions.)

#### Assessment
- Students complete at least one modification challenge
- Students can explain their modification's effect on AI behavior
- Students connect Kiothi AI concepts to broader AI applications

---

## Differentiation by Age

### Ages 10–12
- Focus on Sessions 1–4 (rules, state, sowing, captures)
- Use the physical board extensively before the app — the setup phase and nki are best learned by doing
- Lighter touch on the evaluation function — use the sliders but don't deeply analyze the code
- Skip the minimax tree details in Session 5 — focus on "the AI scores positions and picks the best"
- Modification challenges: focus on A (new factor), C (difficulty levels), and D (board size)

### Ages 13–15
- Full curriculum, all 6 sessions
- Spend extra time on Session 4 (captures, nki, chain) — this is the key conceptual challenge
- Modification challenges: focus on A, C, D, and E
- Connect to algebra: the evaluation function is a weighted linear equation
- Have students trace through `executeMove()` and `checkCapture()` line by line

### Ages 16–17
- Full curriculum with deeper code analysis
- Add complexity analysis: O(b^d) where b = branching factor (~9), d = depth
- Modification challenges: focus on B (smarter setup AI) and E (custom heuristic)
- Discuss state-space complexity: why nki flags make caching harder (transposition tables)
- Introduce Monte Carlo Tree Search as the next step beyond minimax (this is what AlphaGo uses)
- Discuss the setup phase as a form of **opening theory** — connect to chess opening books
- Have students research Enkeshui (Maasai) and compare its rules to Kiothi

---

## CSTA / ISTE Standards Alignment

| Standard | Covered In |
|----------|-----------|
| CSTA 2-A-4-2: Use data to highlight cause-effect relationships | Session 5 (evaluation weights → AI behavior) |
| CSTA 2-A-5-6: Develop programs using procedures/functions | Sessions 2–3 (setup, sowing functions) |
| CSTA 2-CS-3-3: Identify how computer science impacts culture | Session 1 (Meru game culture) |
| CSTA 3A-A-3-3: Evaluate how decisions in algorithm design impact efficiency | Session 5 (search depth, pruning) |
| CSTA 3A-A-5-4: Classify problems as tractable vs. intractable | Session 5 (game tree size, state-space complexity) |
| CSTA 3B-AP-08: Describe how artificial intelligence drives software | Sessions 5–6 (heuristic AI, minimax) |
| ISTE 4: Innovative Designer — iterate on solutions | Session 6 (modification challenges) |
| ISTE 5: Computational Thinker — develop algorithms | Sessions 2–5 |

---

## Assessment Rubric

| Criterion | Novice (1) | Developing (2) | Proficient (3) | Advanced (4) |
|-----------|-----------|----------------|----------------|--------------|
| **Rule comprehension** | Can play with prompting | Can play independently | Can explain rules to others, including setup | Can identify rule interactions (nki + captures + chain) |
| **State understanding** | Knows board arrays exist | Can trace nki flags | Explains why nki metadata is needed | Modifies state structure successfully |
| **Code understanding** | Reads code with help | Traces sowing execution | Explains capture logic independently | Implements new features |
| **AI concepts** | Knows minimax exists | Can describe minimax steps | Explains heuristic + nki factor | Compares search strategies across games |
| **Modification quality** | Followed tutorial | Made simple visual changes | Made meaningful logic changes | Made creative extensions (setup AI, custom heuristic) |
| **Presentation** | Reads from notes | Explains basic concepts | Explains with examples | Answers questions confidently |
| **Cultural awareness** | Knows it's from Kenya | Describes Meru origins | Connects to Giuthi and Enkeshui | Discusses ritual context (Mugwe, left hand) |

---

## Teacher Resources

### Physical Materials
- Egg cartons arranged in 2 rows × 10 cups, or wooden mancala boards with 2×10 pits
- 60 beads, beans, or pebbles per board (30 per player)
- Printed copies of the rules (1 per student pair)

### Digital Resources
- `index.html` — the complete interactive Kiothi app (open in any browser)
- This lesson plan

### Background Reading for Teachers
- Bernardi, B. (1959) — first description of Kiothi among the Meru people
- Needham, R. — ethnographic notes on the Mugwe and ritual significance of the left hand
- *Mancala Board Games* by L. Russ (British Museum Press) — comprehensive reference
- Wikipedia: [Kiothi](https://en.wikipedia.org/wiki/Kiothi) — rules overview
- Mancala wiki at mancala.fandom.com — variant comparisons (Enkeshui, Giuthi)

### Cross-Curricular Connections
- **Math**: Modular arithmetic (sowing paths), combinatorics (game tree size), boolean logic (nki flags), statistics (evaluation weights)
- **Social Studies**: Meru people of Mount Kenya, traditional games, ritual and cultural significance of games
- **Computer Science**: State management, phase-based game design, algorithms, complexity theory, AI/ML
- **Critical Thinking**: Opening strategy (setup phase), timing decisions (when to remove nki), position-dependent rules

---

## Teacher's Quick Reference: Key Functions

| Function | What It Does | Section |
|----------|-------------|---------|
| `createGame()` | Creates initial game state with nki arrays | 1 |
| `cloneGame(g)` | Deep copy of state (including nki arrays) | 1 |
| `buildSowOrder()` | Builds the CCW sowing path (20 slots) | 2 |
| `getPitArray(g, row)` | Returns south[] or north[] array | 2 |
| `getNkiArray(g, row)` | Returns nkiSouth[] or nkiNorth[] array | 2 |
| `oppositeSlot(slot)` | Returns opposite pit (S[i] ↔ N[i]) | 2 |
| `isLeftmost(row, index)` | Checks if pit is player's leftmost (S0 or N9) | 2 |
| `startSetup(g, player)` | Initializes setup phase state | 3 |
| `selectSetupPit(g, state, row, index)` | Player picks a pit to empty during setup | 3 |
| `placeSetupSeed(g, state, row, index)` | Player places one seed during setup | 3 |
| `aiSetupChoice(g)` | AI's setup heuristic redistribution | 3 |
| `markNkiAfterSetup(g, player)` | Marks all seeded pits as nki after setup | 3 |
| `executeMove(g, startRow, startIndex)` | Full move: sow + relay + capture | 4 |
| `checkCapture(g, playerRow, landSlot, sowedIntoEnemy)` | Normal + chain captures | 5 |
| `getValidMoves(g, player)` | All legal moves (pits with seeds) | 6 |
| `checkGameOver(g)` | Game end + remaining seeds to winner | 6 |
| `totalSeeds(g, player)` | Board seeds + captured seeds | 6 |
| `evaluate(g, player)` | Heuristic evaluation (4 factors) | 7 |
| `minimax(g, depth, isMaximizing, alpha, beta, aiPlayer)` | Minimax with alpha-beta pruning | 7 |
| `findBestMove(g, depth)` | Finds AI's best move + scores all moves | 7 |
| `renderBoard()` | Draws SVG board, seeds, nki markers | 8 |
| `handlePitClick(row, index)` | Main click handler (setup + play) | 9 |
| `handleSetupClick(row, index)` | Setup phase click handling | 9 |
| `proceedAfterSetup()` | Transitions from human to AI setup | 9 |
| `startPlayPhase()` | Transitions from setup to play | 9 |
| `aiTurn()` | Executes AI's turn | 9 |
| `newGame()` | Starts a new game | 10 |

---

## Progression: What Comes Next

| Game | Complexity | New Concept | Status |
|------|-----------|-------------|--------|
| Shisima | ★☆☆☆☆ | Minimax basics, full game tree search | ✅ Done |
| Giuthi | ★★☆☆☆ | Heuristic evaluation, alpha-beta visualization, relay sowing | ✅ Done |
| **Kiothi** | ★★★☆☆ | **State tracking (nki), pre-game setup, chain captures, larger board** | **This course** |
| Bao la Kiswahili | ★★★★★ | Complex capture rules, "tax" moves, tournament-level AI, nyumba | Future challenge |

After Kiothi, students understand:
- ✅ How AI searches game trees with heuristics
- ✅ Why game state can include metadata beyond the board (nki flags)
- ✅ How pre-game phases add strategic depth (opening theory)
- ✅ How position-dependent rules create algorithmic complexity (chain captures)
- ✅ How larger boards exponentially increase search difficulty

Bao la Kiswahili will introduce **two-game-phase design** (a mid-game transition like Kiothi's setup→play, but more complex), **special pieces** (nyumba), and **directional capture rules** — building on everything Kiothi teaches about state management and phase transitions.

---

*This lesson plan was created as an educational resource. Kiothi is a traditional game of the Meru people of Mount Kenya, first described by Bernardo Bernardi in 1959. Teachers are encouraged to present the cultural context authentically and to acknowledge the Meru community as the creators and custodians of this game.*