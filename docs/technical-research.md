# Technical Research — Chessboard Playback

> Working research notes as of 29 November 2026. These notes do **not** select a stack or authorize implementation. Status markers: **Fact**, **Accepted**, **Proposal**, **Open**.
> Read alongside [Product Discovery](product-discovery.md).

## The three problems (Accepted observations)

1. **Dependencies:** which movements/events may overlap without breaking chess causality?
2. **Scheduling:** when does each movement/event start and finish?
3. **Spectacle:** among valid schedules, which is easiest to follow and most interesting to watch?

A single mathematical formalism need not solve all three. The chess move sequence is already known from PGN; this is **visual scheduling of a recorded game**, not planning chess moves to reach a position.

Logical chess states after half-moves remain valid, while intermediate visual states need not be legal chess positions: pieces can be between squares.

## Architecture — agreed logical boundaries

**Accepted component names and responsibilities; PGN normalization shown as a necessary logical input step:**

```text
PGN ──► Game normalization ──► Planner ──► Timeline ────────────────┐
                                  ▲           │                    │
                                 Mode         ▼                    ▼
                                            Player ─── time t ──► Projector
                                                                   │
                                                       scene at t  ▼
Appearance ────────────────────────────────────────────────────► Renderer
                                                                   │
                                                                   ▼
                                                                Screen
```

The diagram shows logical data flow, **not** mandatory classes, services, repositories or process boundaries.

- **Game normalization (required data transformation):** parse PGN/SAN; validate and replay moves from the standard starting position; resolve from/to squares, piece identity and special events. Whether this is a separate code module, and which chess library (if any) to use, remain **Open**.
- **Planner:** converts a normalized game and Mode into a schedule. First implementation uses DAG; another implementation (STN/CP) should be substitutable without rewriting downstream components.
- **Timeline:** planner-independent representation of scheduled movements and events, including such events as captures, castling and promotion. No persistence is assumed.
- **Player:** manages the playback clock, Play/Pause, and eventually Seek/Next/Previous/speed/marker navigation. These commands do not recalculate the plan.
- **Projector:** computes the complete visual scene at a requested timeline time `t`, even when multiple pieces are mid-movement. The computation should be reproducible for the same Timeline and time.
- **Renderer:** draws the returned scene according to **Appearance**. Other renderers (e.g. 3D) should not require changing the Planner.
- **Screen (Экран):** the resulting UI/output, not necessarily a separate module.
- **Markers:** points in Timeline useful for navigation. Different marker types and importance levels were accepted as a direction; fields, priorities and generation rules are **Open**.

**Accepted navigation semantics:** jumping to a half-move means seeking to its corresponding time on the battle Timeline. Another piece may still be moving. Pausing may show any intermediate scene. This is not a forced static board position after the move.

**Proposal:** treat Timeline as a minimal intermediate representation (IR) and Projector as the interpretation layer. Exact interfaces, data structures, identity tracking and snapshot/indexing choices are **Open**. Do not implement generalized plugins or storage just because these seams exist.

## Time and constraints

For PGN half-move `i`, let `s_i` and `f_i` denote its scheduled start and finish boundaries. The exact aggregation of multiple movements/events inside a compound half-move (e.g. castling) remains **Open**.

**Accepted global rule — for every Mode and every adjacent pair of PGN half-moves:**

- **Start order:** `s_i <= s_(i+1)`.
- **Finish order:** `f_i <= f_(i+1)`.
- Both inequalities are **nonstrict**: simultaneous starts and simultaneous finishes are allowed, as is overlapping movement.
- Logical events with the same finish timestamp are processed in **PGN order**. When starts coincide, process logical departures consistently with that order.

For individual piece movements, duration may vary from one move to the next, but speed stays constant **during** each movement. For an individual movement, `d = f - s`; artistic duration may be separate from a post-movement effect duration.

**Accepted logical occupancy rule:** a moving piece vacates its origin square when its movement **starts**, even if the rendered figure has not physically left that square. Later half-moves may rely on that square being free. This is a rule for chess-causality dependencies, not a guarantee that rendered figures cannot intersect.

**Other chess-causality constraints** (captures, arrival before reuse of a piece, promotion and compound events) still apply. The global order alone does not imply that every move interaction is safe.

For an STN, a time difference constraint can be expressed as `L_ij <= t_j - t_i <= U_ij`. This is a reference model, **not** an accepted replacement for DAG.

A **half-move** is not always the same as one visual movement: castling moves king and rook. Timeline must eventually handle multiple movements and events associated with a single half-move.

## Mathematical-model research

**Accepted:** start with a **DAG-based Planner** because it looks smallest for the first Pairs implementation. Keep its output independent of mathematical machinery.

| Model | Strength | Limitation for us | Research conclusion |
| --- | --- | --- | --- |
| Precedence DAG | Simple dependencies, efficient earliest-time scheduling | General upper/lower time windows, resource caps and alternative ordering need extra logic | **Selected for first Planner** |
| Simple Temporal Network (STN) | Numerical time-difference constraints; consistency checks | Resource limits, alternatives and artistic optimization are not intrinsic | Alternative if timing requirements expand |
| Constraint Programming (CP; e.g. scheduling constraints) | Handles interval resources, alternative choices, optimization objectives | More modelling, solver complexity and possible performance variability | Alternative for demanding adaptive Modes |
| Simple Temporal Problem with Preferences (STPP) | Expresses soft timing preferences | Depends on preference functions; does not solve all resource constraints | Deferred research |
| Allen interval algebra | Convenient qualitative relations (before/overlaps/meets) | Does not alone compute numerical timings | Useful vocabulary, not selected as scheduler |
| Disjunctive temporal problems | Temporal either/or constraints | More complex; often covered by CP in our comparison | Deferred |
| (Timed) Petri nets, timed automata | Process interactions and formal state verification | Less direct for scheduling a known PGN sequence | Deferred |
| RCPSP | Scheduling problem with precedence + bounded resources | A problem class, not a directly competing software module | Potential future CP formulation |

The comparison is **qualitative**, not a benchmark or a proof of adequacy. All three main approaches can represent simple move-order dependencies and fixed-duration moves. A common implementation challenge is **discovering chess/geometry constraints correctly before solving any timetable**.

**Important limitation:** DAG by itself does not detect geometric collisions. The first DAG Planner can be intentionally small; full resource/concurrency/geometry handling is not implicitly included by the word “DAG”.

## Agreed experiment scenarios (not yet executed)

Evaluate the same input and constraints across representations/strategies as needed:

1. **Independent moves:** `1. e4 e5 2. Nf3 Nc6` — overlap while preserving ordered finishes.
2. **Sequential captures on one square:** `1. e4 d5 2. exd5 Qxd5` — ensure the captures occur in order even when motion overlaps.
3. **Path cleared by the previous half-move:** `1. e4 e5 2. Nf3 Qf6 3. Ng1 Qxf2+` — within pair 3, the queen travels through f3. The knight logically vacates f3 when `Ng1` **starts**. Under the newly accepted global start order, the queen cannot start before the knight, so this particular path-clearing dependency is already satisfied without an extra crossing-time constraint. Check that the Planner does **not** needlessly serialize these movements. Other intermediate-square cases and their exact dependency representation remain **Open**.
4. **Same piece moves again:** later departure cannot precede its prior arrival.
5. **Castling:** one half-move, two piece movements, a special permitted interaction.
6. **Promotion:** movement followed by a piece-identity/type change at the correct event.
7. **En passant:** the captured pawn disappears from its actual square, not the capturing pawn's destination.
8. **Longer combination:** 8–12 half-moves with several simultaneous dependencies; later test parallelism caps and time preferences.

Measure modelling difficulty, clarity/validity of Timeline, number of useful overlaps and behavior of presets. Prior comparisons were *thought experiments*, with example times chosen manually; **no solvers were implemented or benchmarked**.

## Physical interaction and choreography

**Accepted (direction):**

- Avoid accidental collisions where practical. Captures and castling are permitted **special interactions**, not ordinary accidental collisions.
- The initial rule “adjust time but keep straight paths” was **relaxed**: small lateral **Micro-offset** deviations may be applied in the longer-term generic collision mechanism.
- Micro-offset should be a **general mechanism**, not a castling-only hardcoded animation.
- Do not implement unconstrained automatic pathfinding now.
- Stationary pieces do **not** move aside to let a moving piece pass in the first implementation.
- **Accepted future vision, outside MVP:** when a knight moves, its figure travels **between** other pieces instead of jumping over them. Pieces along its passage may temporarily move aside and return. This is an explicit future exception to the first-implementation restriction on stationary figures.
- The first parallel-animation experiment may permit accidental visual overlaps. Geometry analysis is deferred until the feature is tackled.

**Open / risks:**

- Whether a small offset always suffices is **not proven**. Shrinking piece graphics creates clearance, but does not necessarily resolve two objects following an identical path or conflicts involving fixed obstacles.
- Piece size, hitboxes, allowable side clearance, board boundaries, collision resolution priority (time vs offset), fallback when no collision-free movement exists.
- Appearance changes visual size/geometry; a collision-aware Planner may need geometry information without coupling to a specific Renderer. The exact boundary is **Open**.
- The timing of allowed contact and disappearance for captures is not specified.

### Castling — accepted MVP minimum; advanced choreography deferred

In standard short castling, a king moves e1→g1 and the rook h1→f1. Their straight visual paths pass through one another. **Sequential movement by itself does not solve this geometric conflict.**

**Accepted MVP behavior:** castling is one half-move with two visual movements. King and rook may follow straight paths and visually cross; the resulting chess state and their destination squares must be correct. Collision-free choreography is **not** required for MVP.

Future alternatives considered, *none chosen for post-MVP*: a fixed rook jump; local sidestep; custom avoidance path; instant reposition; or a choreographed “warrior” interaction. The detailed choreography is **Open**.

## Mode, Appearance and settings

**Accepted:** Mode = scheduling/parallelism; Appearance = board/piece/visual presentation. They are independent. Modes are conceived as presets of settings, and Custom settings are a future capability; the exact schema remains **Open**.

**Modes discussed:** Classic (strict sequential), Pairs (fixed, disjoint two-half-move groups played sequentially; overlap is permitted within each group, **MVP**), adaptive “Flow”, maximal “Battle” (both working names, not settled product definitions). Group size and simultaneous moving-piece count are different parameters. The Pairs grouping rule does not define the scheduling model for other Modes.

**Proposal for ownership of settings:**

- Planner: limits/dependencies/overlap and calculated movement durations.
- Timeline: output data; not necessarily user-configurable.
- Player: playback time and viewing speed (different from piece motion speed).
- Renderer: Appearance, size, visuals and effects.
- A configuration UI could assemble named presets, but must not hide conceptual differences between Mode and Appearance.

Separate artistic movement duration from post-arrival effects; visual effects may require coordination with the Timeline, but the detailed contract is **Open**.

## Existing-product evidence and caveats

- [Lichess Chessground](https://github.com/lichess-org/chessground), especially `src/board.ts` and `src/anim.ts`, is a reference for standard chess animation. In the examined code, castling updates king/rook positions and animation is computed from before/after positions. This is **not** an established solution for physical collision avoidance.
- [Google OR-Tools scheduling examples](https://developers.google.com/optimization/scheduling/job_shop) illustrate CP scheduling constraints; their existence does not establish that CP is needed here.
- Chess.com and other chess players already provide ordinary move playback. Their animation behavior is a reference for usability, not proof that our parallel playback exists or is desirable.
- A direct Chess.com game-link import should be **tested**, not assumed to be a documented, reliable one-game public API. PGN paste is the agreed MVP fallback.

## What remains open before implementation planning

1. Smallest representative game for the first Pairs experiment; the MVP must demonstrate positive-duration overlap for movements with no dependency forcing complete sequential execution (for example `1. e4 e5 2. Nf3 Nc6`).
2. Exact Timeline/Projector contract, including move identity, compound events and seek semantics.
3. How to choose start offsets and varying durations with the minimal DAG implementation while satisfying both global start/finish order and chess-causal dependencies. The simple `Ng1`/`Qxf2+` path-clearing case is handled by start order; other intermediate crossing or capture events may need explicit constraints.
4. How to validate special events while maintaining ordered completion and continuous motion.
5. What quality threshold makes permitted visual intersections unacceptable.
6. When to begin marker navigation and richer Mode settings.
7. Stack, platform and deployment decisions — **not chosen by Pet Template**.

**Next step (Proposal):** write a short, testable first-implementation plan after the owner reviews these records. These research records contain no application code or backlog.
