# Backlog — Chessboard Playback

> Planning candidates, not implementation authorization. Product scope and accepted decisions live in [Product Discovery](product-discovery.md); dependency and scheduling details in [Technical Research](technical-research.md).
> Priorities are initial suggestions. No item is marked Ready before a task-readiness assessment.

## Legend

### Type

| Type | Description |
| --- | --- |
| Value | User-visible capability |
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
| — | Task-readiness not yet run |
| Ready | Ready to implement, after owner review |
| Design | Needs analysis or an owner decision |
| Blocked | Waiting for a concrete prerequisite |

## Workflow

- Keep one candidate per row in `Todo`. IDs are stable and never reused; refer to them as `ID-1`, `ID-2`, etc. They are not GitHub Issue/PR numbers.
- Use the existing `task-readiness` skill when selecting a candidate. It may recommend `Ready`, `Design` or `Blocked`; the owner decides what to accept. `Ready` alone does not authorize code changes.
- Implementation requires owner approval, an isolated branch and a PR. Move an item to `Done` only when its agreed outcome is delivered and the PR is merged. Preserve its ID.
- Move abandoned items to `Cancelled` with a reason. Do not silently delete rows.
- GitHub Issues and extra task files are optional. No automation, mandatory labels, sweep schedule or fixed Ready quota is introduced by this document.
- The first fixed-game visual experiment (`ID-2`) is smaller than MVP; general PGN support is a later step. Technologies and dates are **Open**.

## Todo

<!-- prettier-ignore -->
| ID  | Title                      | Type     | Level  | State   | Notes                                               |
| --- | -------------------------- | -------- | ------ | ------- | --------------------------------------------------- |
| 1   | Choose minimal dev stack   | Ops      | High   | —       | Owner choice before the first implementation        |
| 2   | Build Pairs visual demo    | Value    | High   | —       | Fixed game; overlap, ordered starts/ends, pause     |
| 3   | Add PGN main-line input    | Value    | High   | —       | Standard initial position; ignore variations        |
| 4   | Normalize chess moves      | Quality  | High   | —       | Piece identity, paths, captures, special events     |
| 5   | Build Pairs DAG planner    | Value    | High   | —       | Chess causality and global start/finish order       |
| 6   | Project timeline scene     | Quality  | High   | —       | Deterministic positions mid-motion at time t        |
| 7   | Render special chess moves | Value    | High   | —       | Captures, castling, en passant, promotion           |
| 8   | Evaluate MVP playback      | Quality  | High   | —       | Watch 2-3 games; test spectacle/readability         |
| 9   | Test Chess.com game links  | Value    | Low    | —       | Feasibility first; PGN paste is MVP fallback        |
| 10  | Add more playback modes    | Value    | Low    | —       | Classic, adaptive/maximal, presets, Custom          |
| 11  | Add collision mitigation   | Quality  | Low    | —       | Generic Micro-offset; only after visual evidence    |
| 12  | Choreograph knight path    | Value    | Low    | —       | Travel between pieces; they yield and return        |
| 13  | Add navigation markers     | Value    | Low    | —       | Seek/jump and importance levels                     |
| 14  | Export playback video      | Value    | Low    | —       | Video/GIF after MVP                                 |

## Done

<!-- prettier-ignore -->
| ID | Title | Type | Level | Notes |
| --- | --- | --- | --- | --- |

## Cancelled

<!-- prettier-ignore -->
| ID | Title | Type | Level | Notes |
| --- | --- | --- | --- | --- |
