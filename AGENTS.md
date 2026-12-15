# AGENTS.md

Instructions for coding agents working in this repository.

## Read first

- `README.md`: what eohunter is and how a player runs it.
- `docs/guides/contributing.md`: the delivery flow, conventions, review order, and the bar for changes. It is authoritative.
- `docs/guides/architecture.md`: the engine, behaviors, Actions, World, events, and where rules live.
- Documentation for the area you touch: `docs/guides/routines.md`, `profiles.md`, `extending.md`, `strict-group-movement.md`, `combat-buffs.md`, `coordination.md`, and `docs/flows/`.

## What the project is

eohunter is a GemStone IV hunting script for Lich 5, written as an engine of small behaviors over a read-only World facade, with one command contract (Actions). CI runs Ruby 3.4. Do not fork Lich: a gap in Lich is a separate `elanthia-online/lich-5` pull request, named in the PR description, and the `required:` line in `scripts/eohunter.lic` waits for the Lich release that carries it.

## Commands

CI is authoritative. It sets up Ruby 3.4, clones `elanthia-online/libeo` into `libeo/`, and runs:

```sh
LIBEO_DIR="$PWD/libeo" bundle exec rspec
bundle exec rubocop
ruby -c scripts/eohunter.lic
for f in scripts/eohunter/*.rb; do ruby -c "$f" >/dev/null || exit 1; done
bundle exec rake gem
```

Locally, point `LIBEO_DIR` at a libeo checkout, or put it beside this repository:

```sh
LIBEO_DIR=/path/to/libeo bundle exec rspec
bundle exec rubocop
```

`LICH_EXECUTION_GUARD_ROOT` is only needed for the native guard specs; without it those examples are skipped. `bundle exec rake doc` and `bundle exec yard stats` must keep 100% documented YARD coverage. There is no offline way to exercise a hunt outside the specs, and agents must not start a real Lich session or play the game.

## Conventions in brief

- Ruby 3.4. Source files, including `.lic` files and comments, are ASCII-only: no em dashes, curly quotes, or other non-ASCII characters. CI enforces this with a custom cop.
- RuboCop runs Layout/Lint cops and a few custom/Security cops; Style cops are off. Respect the existing configuration rather than disabling cops.
- Every module, class, constant, and public method needs YARD docs. Rules cite upstream functions by name, never line numbers.
- Every behavior and action needs a spec. Specs fake the world with structs/OpenStructs and stub the send seam; they never talk to Lich. Keep examples cheap; the full suite should stay near twenty seconds.
- Commits: imperative one-line subject prefixed `feat:`, `fix:`, `refactor:`, `docs:`, `build:` or `test:`, plus a body when the why needs more than a line.
- A change to the routine language, profile keys, or a behavior's rules updates the matching guide under `docs/guides/`.
- Review order: does Lich already do this; does the change read through World and send through an Action; is the rule cited; is there a spec that would fail without the change; does the docstring say what the method does; then the code.

## Autonomous factory rules

This fork is driven by the SoftwareFactory. When picking up an issue labeled `factory:working`:

- Work only in the branch and worktree named in the issue comment or factory state. Implement the issue and its acceptance criteria; do not add unrelated scope.
- Never edit `.github/**`, `.rubocop.yml`, `.rubocop/**`, `.rspec`, or `spec/spec_helper.rb`, and never add or remove the `factory:human-approved` label yourself. If the task genuinely requires a protected change, stop and report BLOCKED with the reason.
- Never delete, skip, or weaken tests or assertions to get green. Add or update tests that prove the change.
- Never push to the `upstream` remote (`elanthia-online`), create tags or releases, or run release/deploy workflows. The factory orchestrator pushes the `factory/*` branch and opens the pull request.
- Do not edit files outside your worktree. Do not commit generated output (for example `dist/`, `doc/`, `libeo/`, `.bundle/`, or `Gemfile.lock`).
- If an issue is ambiguous, contradictory, or needs a decision, stop and report BLOCKED with a concrete question instead of inventing scope.
