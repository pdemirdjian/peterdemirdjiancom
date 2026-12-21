# Issue tracker: Paperclip

Issues and specs for this repo live in **Paperclip**, in the **peterdemirdjiancom** project (one Paperclip project per repo). Use the Paperclip tools (`create_task`, `get_task`, `search_tasks`, `comment_on_task`, `set_dependencies`); do not use `gh issue` — GitHub Issues is not the tracker for this repo.

> **History:** this repo used to track work in Linear (team `PDE`). That team is **retired** and read-only history is kept in Linear. Issues were imported into Paperclip and each imported issue carries a link back to its Linear original. Older `PDE-*` references in code comments, commits and docs still point at those Linear issues.

## Conventions

- **Create an issue**: `create_task` in the peterdemirdjiancom project, with a title and a markdown description (real newlines).
- **Read an issue**: `get_task` by identifier; read the discussion via the task's comments.
- **List issues**: `search_tasks` scoped to the peterdemirdjiancom project, filtered by label and status as needed.
- **Comment on an issue**: `comment_on_task`.
- **Apply / remove labels**: update the task's labels; use the triage labels `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human` (see `docs/agents/triage-labels.md` where present).
- **Close**: set the status to done (or cancelled for wontfix), with a closing comment.

## When a skill says "publish to the issue tracker"

Create a Paperclip issue in the peterdemirdjiancom project.

## When a skill says "fetch the relevant ticket"

`get_task` for the identifier, plus its comments for the discussion.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single Paperclip issue with **child** issues as tickets.

- **Map**: a single issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body.
- **Child ticket**: a sub-issue of the map (set the parent when calling `create_task`). Labels: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, assign the ticket to the driving dev.
- **Blocking**: Paperclip issue dependencies (`set_dependencies`). A ticket is unblocked when every blocker is done.
- **Frontier query**: list the map's open sub-issues; drop any with an open blocker or an assignee; first in map order wins.
- **Claim**: assign the issue to yourself, the session's first write.
- **Resolve**: comment the answer, move the issue to done, then append a context pointer to the map's Decisions-so-far.
