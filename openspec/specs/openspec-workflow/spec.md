# openspec-workflow Specification

## Purpose
Work with one OpenSpec CLI version everywhere, keep the specs and changes valid with it, and keep OpenSpec skills machine-wide rather than committed.

## Requirements

### Requirement: The OpenSpec CLI version is pinned
`openspec/cli.pin` SHALL hold one line, the version of `@fission-ai/openspec` that every OpenSpec command of this repository (by agents and by CI) runs with.

#### Scenario: CI runs the pinned version
- **WHEN** the `openspec` CI job runs and no global `openspec` of the pinned version is installed
- **THEN** it runs `npm exec --yes --package=@fission-ai/openspec@<pin> -- openspec`

### Requirement: OpenSpec skills are machine-wide, not committed
Project-local `openspec`, `openspec-*` skills, and `.openspec-target` SHALL NOT be committed under `.claude/skills/` or `.agents/skills/`. `openspec/check.sh` SHALL fail when any are present.

#### Scenario: Committed project-local skill
- **WHEN** `.claude/skills/` or `.agents/skills/` contains `openspec`, `openspec-*`, or `.openspec-target`
- **THEN** the check fails and names each committed entry

### Requirement: CI validates the OpenSpec tree
The `openspec` CI job SHALL run `openspec/check.sh`, which SHALL fail when `openspec validate --all --strict` reports any error or warning, or when any rule of this capability's other scenarios is broken.

#### Scenario: Strict validation warning
- **WHEN** a main spec has a requirement longer than 500 characters
- **THEN** the check fails with the validator's message

#### Scenario: Placeholder Purpose
- **WHEN** a main spec's Purpose starts with `TBD - created by archiving change`
- **THEN** the check fails and names the spec

#### Scenario: Change written by hand
- **WHEN** an active change directory under `openspec/changes/` has no `.openspec.yaml`
- **THEN** the check fails and names the change

#### Scenario: Open task in the archive
- **WHEN** an archived change's `tasks.md` has a `- [ ]` line without `[human]`
- **THEN** the check fails and names the line

#### Scenario: Open human task in the archive
- **WHEN** the only open tasks of an archived change are marked `[human]`
- **THEN** the check passes
