# CLAUDE.md

Workflow rules for Claude Code sessions on godot-yse. Read
[`PROJECT_OVERVIEW.md`](PROJECT_OVERVIEW.md) first: it holds the design decisions.

## How we work

1. **Issues first.** Every change starts as a GitHub issue. Branch from `main` as
   `<issue-number>-<short-slug>`, PR back to `main`. Only a trivial doc fix is exempt.
2. **Complete, not nearly.** A subsystem is done when every function of its C header is
   bound, or listed with a reason in the coverage check's exceptions.
3. **dart-yse is the example** for what to wrap and how it behaves (`~/dev/dart-yse`, or
   its repository). Follow its choices unless Godot has its own way of doing it.
4. **What the C API lacks is added in YSE**: file an issue in `yvanvds/yse-soundengine`
   and wait for it. No workarounds here.
5. **Tests** run in headless Godot on the offline engine, so they need no sound device.
   Each class gets tests of its behaviour, not of the plumbing.
6. **Help**: every public class, method, property and signal has a description in the
   editor's help, in the same change that adds it.

## Boundaries

- Don't push to `main` without confirmation, and don't skip hooks.
- Don't edit `third_party/` or anything in `src/generated/` by hand.
- Don't call GDScript from the audio thread.
- Don't commit built libraries.

## Workflow

Read by the global `/work-issues` skill and its per-issue workers.

- Integration branch: `main`.
- Gates: added by the first issue, together with the build.
- max-lanes: 1 until the build is in place.
