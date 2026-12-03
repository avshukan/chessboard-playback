# Product Discovery — Chessboard Playback

> Status: working record of owner discussions, 23–29 November 2026.
> This document distinguishes **Fact**, **Accepted**, **Proposal**, and **Open**.
> **Accepted** means explicitly agreed in conversation, not implemented or merged.

## Product Vision

Chessboard Playback reimagines the **visual timing** of a recorded chess game. A game is a fixed, ordered sequence of legal half-moves, but the movements representing those half-moves may overlap in time, making the game look more like a continuous battle.

Chess rules, move order, and the resulting game are **not** changed. The product is primarily a spectacle for its owner's enjoyment and a practical exercise in building a complete project with AI assistance. A mass audience or commercial market fit is **not** a goal.

Future interest: video export and chess pieces represented by people/warriors. Both are **outside MVP**.

## Starting point (Fact)

- Repository: [avshukan/chessboard-playback](https://github.com/avshukan/chessboard-playback).
- Bootstrapped from Pet Template v0.1.0 (commit `6aff828`), then updated to v0.2.0 in PR #2 (commit `8979c49`). Repository instructions include `AGENTS.md`, `CLAUDE.md`, and basic agent skills.
- At the beginning of discovery, no application code or chosen stack was present.
- The repository's `AGENTS.md` requires owner approval for material decisions and branch/PR-based changes.

## Product direction (Accepted)

- A user can eventually choose a **Mode (Режим)**: rules for scheduling and parallelism.
- Modes can be named presets with fixed combinations of settings. A **Custom** preset with editable settings is a future direction; exact parameters and UI are **Open**.
- **Appearance (Оформление)** is separate from Mode: a given timing mode need not imply a particular visual style.
- **Classic** (sequential half-moves) and **Pairs** (adjacent pairs with overlapping movements) remain distinct desired modes. Other modes, including adaptive/maximal parallelism, remain under exploration. None is cancelled by selecting Pairs for MVP.
- The original “chunks” idea is a useful way to describe Pairs, **not** a required universal model of time.
- **Global timing rule for every Mode:** the start times and finish times of consecutive PGN half-moves are each nondecreasing: `s_i <= s_(i+1)` and `f_i <= f_(i+1)`. Simultaneous starts and finishes are allowed, including within Pairs. When logical events finish at the same time, apply them in PGN order. Movements may still overlap.
- A movement can have its own duration; the same piece can move at different speeds on different half-moves. Its speed is constant **during one movement**.
- Duration may depend on distance and artistic considerations. Extra movement time and separate event-effect time are distinct possible controls.

## MVP — agreed scope (Accepted)

**Primary user story:** paste the PGN of a game that starts from the standard chess position, press **Play**, and watch the main line on a 2D chessboard as partly overlapping movements.

| Area | MVP behavior |
| --- | --- |
| Input | Paste valid PGN; support the main line only |
| Initial position | Standard chess starting position; no custom starting FEN |
| Chess rules | Correct moves and standard special events: captures, castling, en passant, promotion |
| Board | 2D, ordinary chess pieces |
| Mode | **Pairs** only: fixed, non-overlapping groups of two consecutive half-moves; intra-pair overlap where dependencies permit; completion order preserved |
| Timing | Per-movement durations can vary; speed stays constant within a movement |
| Playback | Play/Pause, including pause and resume during an unfinished movement |
| End state | Board agrees with the final position of the imported main line |
| First implementation | DAG-based Planner, behind a replaceable Planner boundary |

**Pairs definition (Accepted):** the PGN main line is split into fixed groups of half-moves 1–2, 3–4, etc. Since MVP games start from the standard position, each complete pair is one White move and Black's reply. A new pair begins **only after the previous pair has fully finished**; there is no inter-pair overlap. Movements within one pair may overlap while respecting the global start/finish order and chess-causality dependencies. If the game has an odd number of half-moves, its final unpaired half-move plays alone. Only the pair grouping and inter-pair separation are specific to **Pairs**; the start/finish order applies to all Modes.

**Important scope distinction:** the **first working experiment** may show accidental visual intersections of pieces. Universal collision avoidance, including Micro-offset, is **not a prerequisite to demonstrate parallel playback**.

**PGN source:** a link to a finished Chess.com game is the preferred *user experience*, but direct loading from the link is not assumed available. A narrowly scoped feasibility check may be done first; if retrieval is hard or fragile, PGN paste is sufficient for MVP.

**MVP castling minimum (Accepted):** king and rook are two visual movements belonging to one chess half-move. They may use straight paths and visually pass through each other. The final squares and chess state must be correct. More sophisticated collision-free choreography is deferred.

## MVP acceptance criteria (Accepted)

Technical:

1. A correct PGN main line from the standard starting position can be replayed fully.
2. All standard moves and special events are represented correctly; **chess-causality dependencies**, including [logical path clearing](technical-research.md#time-and-constraints), are respected even if rendered figures temporarily intersect. The final position matches the source game.
3. **Nontrivial parallelism is required:** for a Pairs group with no chess-causal requirement to run its two half-moves sequentially, their movement intervals must overlap for a **positive** amount of time (not just share an endpoint), while preserving the global start/finish order. Such independence is determined by the moves and their event dependencies, **not** by an arbitrary Planner label. For example, verify overlap in both pairs of `1. e4 e5 2. Nf3 Nc6`. A dependency can delay an event without forcing both complete movements to be sequential; avoid treating any interaction as an automatic ban on overlap.
4. Play/Pause works even in the middle of movement, and playback resumes correctly.

Product:

1. Watch 2–3 games with different characteristics.
2. Evaluate whether the result actually feels like a parallel battle.
3. Check whether the action is understandable rather than visually chaotic.
4. Most importantly: **would the owner want to watch another game?**

The qualitative judgment is part of success. Technical correctness alone is insufficient.

## Deliberately outside MVP (Accepted direction)

- Multiple selectable Modes and editable Custom settings UI.
- Adaptive/maximal parallelism.
- Full manual navigation (Next/Previous, seeking, marker-based jumps) as user-facing features; design should **not prevent** them.
- Arbitrary FEN starting positions; PGN variations/comments/engine annotations as playback content.
- 3D, characters/warriors, elaborate scene choreography, camera movement.
- Video/GIF export.
- General collision avoidance, automatic pathfinding, stationary-piece sidestepping, and a production-ready Micro-offset mechanism.
- Unneeded backend, accounts, storage, infrastructure, or a chosen implementation stack.

These are scope boundaries for the first MVP, not permanent rejections.

## Smallest experiment before universal PGN support (Accepted)

Start with **one predetermined game** and a minimal 2D animation that proves Pairs is visually meaningful. No general PGN import is required for this experiment; general PGN is required for MVP.

**Accepted (2 December 2026):** this first experiment is a minimal **reusable foundation for MVP**, not a throwaway prototype. The owner evaluates its visual result before proceeding with broader MVP implementation. Build only what the fixed-game demonstration needs; broader game support follows later.

Test:
- visible overlap of two consecutive half-moves;
- completion order;
- pause/resume at intermediate positions;
- at least one capture or other special event, if feasible within the bounded experiment.

Avoid adding the full collision system before this experiment.

## Open product questions

- Exact settings of Modes, presets and Custom, including interpretation of “maximum parallelism”.
- Timing formulas, artistic effects and visual readability thresholds.
- Castling choreography beyond the agreed straight-path MVP minimum, and other detailed path shapes (including knight movement).
- Formal semantics of completion for compound events and of permitted interaction.
- How much collision handling is essential for a satisfying MVP after watching actual playback.
- Which navigation markers matter and what importance levels mean.
- Detailed development stages, technological stack and deployment: **not yet approved**.

## Next action (Proposal, not authorization to code)

Review this discovery record, agree on a small implementation-stage plan and verify the first animation against the visual acceptance criteria. See [Technical Research](technical-research.md) for architecture and mathematical-model trade-offs.
