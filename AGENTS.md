# CLAUDE.md

## Agent skills

| Before you | Read |
|---|---|
| file, read, label or close an issue | `docs/agents/issue-tracker.md` |
| apply a triage role | `docs/agents/triage-labels.md` |
| name a domain concept or contradict a recorded decision | `docs/agents/domain.md` |

## Map

The territory map is [`docs/map/README.md`](docs/map/README.md). Read it before designing a change (in `read-it`), and follow the blast radius of every territory the change touches. After it lands (in `sweep`), update the notes whose claims it changed. When a fix reveals a fact, ask whether it holds at every site that shares the same assumption; if it does, the fix lands with an invariant note.

## Comments

A comment is one of: a license header; behaviour forced by an outside dependency, platform, vendor or protocol we cannot reshape (Rust's `SAFETY:` on `unsafe` is one); a tool directive; a doc comment on a public API; an issue or RFC link for a constraint the code cannot express. Nothing else: a surprise in our own code is fixed, not explained.

A measured value, an outside constraint and the reason behind a design judgement go to the territory note under `docs/map/`. Where none seems to hold it, search the folder and the code symbol first; only then start a new note, named for what the system does there, not for the file. A workaround's reason goes nowhere: the workaround is fixed. History goes to the commit message. Comments written before this rule may still carry what the map keeps: never delete one whose content the map does not yet hold — move it there first.

The refactoring standard is `docs/agents/refactoring.md`; `check-it`'s refactoring reviewer reads it.
