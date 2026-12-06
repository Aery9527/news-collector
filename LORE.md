# LORE

- news-collector collects news from configurable sources, processes each item, and determines how to deliver the processed result.

## Go Source Layout

- Go source files MUST be placed under one of the top-level directories `cmd/`, `internal/`, or `pkg/`.
- Executable entry points MUST live under `cmd/`.

## Mistral Integration

- The news pipeline MUST use [Mistral conduit](https://github.com/Aery9527/mistral/tree/main/pkg/conduit). Its `Handler` coordinates the three stages in order.
    1. `Source` collects raw items through plugins. Configuration MUST allow adding or removing news sources, such as news outlets in different countries or an individual account's X posts.
    2. `Processor` transforms collected items, for example by extracting tags or normalizing content.
    3. After processing, determine the output destination and deliver the result through a `Receiver`, for example to a database or LINE.
- Application logging MUST use [Mistral logs](https://github.com/Aery9527/mistral/tree/main/pkg/logs).
- Application error handling MUST use [Mistral errs](https://github.com/Aery9527/mistral/tree/main/pkg/errs).

## Git Branches

- `main` is the default branch. Changes MUST enter `main` through a pull request from this repository's `develop` branch. MUST NOT push changes directly to `main`.
- At the start of a session, MUST check the current branch before making repository changes.
- On `main`, if no working-branch question has been asked and no branch choice has been provided in this session, MUST ask whether to work on `develop` or a branch targeting `develop` and wait for the user's choice before making changes.
- MUST NOT ask about the working branch more than once in the same session, including after a new task starts or the branch changes. Retain the user's choice unless the user changes it. If the first question is unanswered, keep waiting without asking again.

## Document Structure

- Rules shared by every agent live in [LORE.md](LORE.md); host entry files hold only routing or rules for that host alone.
- `LORE`, `AGENTS`, `CLAUDE`, and `CODEX` MUST each have an English file without suffix and an equivalent Traditional Chinese file with the `_ch` suffix; MUST update both in the same change. Any other agent document MAY add a `_ch` counterpart, and the pair MUST then stay equivalent. A `_ch` file links to `_ch` targets when they exist.
- Agent documents hold only stable rules; MUST NOT write task progress, temporary state, or ongoing migrations into them.
- [README.md](README.md) is a Traditional Chinese human-reader document.
- Project skills live in `.agents/skills/<skill-name>/`; MUST NOT create skill files directly under `.claude/skills`, which is a local link to `.agents/skills`.
