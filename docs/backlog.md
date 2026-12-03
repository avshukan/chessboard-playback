# Backlog — Chessboard Playback

> Planning candidates, not implementation authorization. Product scope and accepted decisions live in [Product Discovery](product-discovery.md); dependency and scheduling details in [Technical Research](technical-research.md).
> Priorities are suggestions, not an owner-approved implementation schedule. All initial State values are `—`.

## Legend

### Type

| Type | Description |
| --- | --- |
| Value | New functionality, including internal enabling components |
| Quality | Correctness, usability, reliability or performance |
| Refactor | Internal cleanup (when code exists) |
| Ops | Developer tooling, delivery and infrastructure |

### Level

| Level | Description |
| --- | --- |
| High | Needed for the MVP or its first experiment |
| Medium | Useful, but can wait |
| Low | Later idea or optional improvement |

### State

| State | Description |
| --- | --- |
| — | Task-readiness has not been accepted by the owner |
| Ready | Owner accepted readiness; implementation needs separate approval |
| Design | Owner accepted the need for analysis or a decision |
| Blocked | Owner accepted a finding of a concrete prerequisite |

## Workflow

- Keep one candidate per row in `Todo`. IDs are unique and never reused. Refer to them as `ID-1`, `ID-2`, etc.; these are not GitHub Issue/PR numbers. New items receive the next number after the highest ID across all three tables.
- Use the existing `task-readiness` skill for preparation. It **recommends** `Ready`, `Design` or `Blocked`; only after the owner accepts the assessment may an authorized PR update the State cell. `Ready` does **not** grant permission to implement.
- Development requires separate owner approval, a working branch and a PR. For an implementation task, the delivering PR normally also moves its row to `Done`, so the completion is recorded upon merge. For a decision/research task without code, record the accepted outcome in a docs PR, moving it to `Done` in that PR. No additional PR is required just to close an item when the delivering PR already updates the backlog.
- An item moves to `Done` only when its agreed outcome is delivered and accepted. In `Done`, Notes records the delivering PR and/or a pointer to the recorded decision. Move abandoned items to `Cancelled` by owner decision; its Notes records the reason. Never silently delete a row.
- **Accepted (2 December 2026):** ID-2 is the first reusable MVP implementation and visual checkpoint, not a throwaway prototype; see [Product Discovery's experiment](product-discovery.md#smallest-experiment-before-universal-pgn-support-accepted). For one fixed game, ID-2 provides minimal scheduling, a time-based scene, a 2D board with moving pieces, and Play/Pause/resume. Its experiment also tests overlap, ordered starts/finishes and, if feasible, a capture or special event.
- ID-5, ID-6, ID-15 and ID-16 **extend the ID-2 foundations** to arbitrary normalized games; they are not prerequisites for the fixed-game demo. Reassess ID-3 through ID-8 and ID-15 through ID-16 after the ID-2 visual checkpoint. Dependencies in Notes are proposed planning constraints for readiness review, not automatically accepted designs; row order is **not** a strict execution sequence.
- Preserve the table header widths when editing. Shorten long cells instead of re-padding other rows; every row uses the same widths as its section header. The `prettier-ignore` comments protect the layout if a formatter is later installed.
- GitHub Issues and extra task files are optional. No automated triage/promotion, labels, sweep schedule or Ready quota is introduced here. Technology choices, timelines and detailed task contracts remain **Open**.

## Todo

<!-- prettier-ignore -->
| ID  | Title                      | Type     | Level  | State   | Notes                                               |
| --- | -------------------------- | -------- | ------ | ------- | --------------------------------------------------- |
| 1   | Choose minimal dev stack   | Ops      | High   | —       | Support ID-2 as reusable MVP base                   |
| 2   | Build Pairs visual demo    | Value    | High   | —       | Needs ID-1; reusable MVP base; see experiment       |
| 3   | Add PGN main-line input    | Value    | High   | —       | Paste UI and main-line input; needs ID-4            |
| 4   | Normalize chess moves      | Value    | High   | —       | PGN/SAN parse, validate, replay; after ID-2         |
| 5   | Extend Pairs DAG planner   | Value    | High   | —       | Extend ID-2 scheduling; needs ID-4                  |
| 6   | Extend timeline projection | Value    | High   | —       | Extend ID-2 projection; needs ID-5                  |
| 7   | Handle special chess moves | Value    | High   | —       | Needs IDs 4-6,16; full event-to-visual slice        |
| 8   | Evaluate MVP playback      | Quality  | High   | —       | Needs IDs 3-7,15-16; watch 2-3 games                |
| 15  | Extend playback control    | Value    | High   | —       | Extend ID-2 playback to PGN; needs ID-6             |
| 16  | Extend 2D board view       | Value    | High   | —       | Extend ID-2 rendering to PGN; needs ID-6            |
| 9   | Test Chess.com game links  | Value    | Low    | —       | Optional feasibility; PGN paste remains MVP         |
| 10  | Add more playback modes    | Value    | Low    | —       | Classic, adaptive/maximal, presets, Custom          |
| 11  | Add collision mitigation   | Quality  | Low    | —       | Generic Micro-offset; after visual evidence         |
| 12  | Choreograph knight path    | Value    | Low    | —       | Pass between pieces; they yield and return          |
| 13  | Add navigation markers     | Value    | Low    | —       | Seek/jump and importance levels                     |
| 14  | Export playback video      | Value    | Low    | —       | Video/GIF after MVP                                 |

## Done

<!-- prettier-ignore -->
| ID  | Title                      | Type     | Level  | Notes                                                         |
| --- | -------------------------- | -------- | ------ | ------------------------------------------------------------- |

## Cancelled

<!-- prettier-ignore -->
| ID  | Title                      | Type     | Level  | Notes                                                         |
| --- | -------------------------- | -------- | ------ | ------------------------------------------------------------- |
