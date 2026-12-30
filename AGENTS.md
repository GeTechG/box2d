# box2d — agent guide

Independent fork of `openfl/box2d` (the Haxe port of the Box2D 2D physics engine). Its consumers pin it by commit; they do not dictate how it is worked on. This file is the source of truth here.

## Commits
- Every commit is **code** (library sources under `box2D/`, upstream metadata such as `haxelib.json`, `include.xml`, `README.md`, upstream's own workflows) or **infrastructure** (the paths listed in `.github/infra-paths`: this file, `openspec/`, `tools/`, our CI and scripts, the agent configs and skills). Never both — CI rejects a mixed commit.
- Code commit messages are written as for upstream `openfl/box2d`: a plain imperative summary of the library change, no mention of consumers or their paths.
- OpenSpec artifacts are infrastructure commits and never share a commit with code.
- An upstream PR is a cherry-pick of one task's code commits; keep them self-contained — they must build without any infrastructure commit.
- Changing the list of infrastructure paths is an infrastructure commit.

## Toolchain
Run `tools/setup.sh` once in every checkout or worktree, before anything else. It is the only setup step.
- **Compiler.** Build and type only with the pinned Haxe 5: `.haxe/haxe` with `HAXE_STD_PATH=.haxe/std`. Never the system `haxe` (4.x). The pin is `tools/haxe-build.pin` — one line, `<build key> <sha256 of the archive>`, a build of `GeTechG/haxe`; changing the compiler is a one-commit change to that file.
- **OpenSpec.** The CLI version is pinned in `openspec/cli.pin` (one line, e.g. `2.4.1`); it is installed globally — `npm i -g @fission-ai/openspec@$(cat openspec/cli.pin)` (or standalone `openspec install $(cat openspec/cli.pin)`) — and CI runs `npm exec --yes --package=@fission-ai/openspec@$(cat openspec/cli.pin) -- openspec …`. Its skills are machine-wide (`openspec init --scope global` / `openspec update` globally), not committed in `.claude/skills/` or `.agents/skills/`. A bump is one commit: raise the global install, refresh global skills with `openspec update`, and change `openspec/cli.pin` (`bash openspec/check.sh` fails if any project-local OpenSpec skill or `.openspec-target` is committed).
- The library has no dependencies. Its tests live in `test/` (entry point `test/TestMain.hx`) and run with `bash test/run.sh`.
- **Serena** (symbol navigation, configured in `.mcp.json` and `.codex/config.toml`) uses the language server and the display config `.serena/lsp.hxml` the script generates. Re-run the script after adding or removing source files or changing the pin, then restart Serena.
- **Reference lists are not exhaustive.** The language server can miss call sites, and misses more when a module of `.serena/lsp.hxml` does not compile (the script fails loudly then). Before a rename or a removal, check against a text search (`grep -rn`).
- **ast-grep** (`.ast-grep/ast-grep`, configured by `sgconfig.yml`; version and grammar commit — `GeTechG/tree-sitter-haxe` — are pinned in `tools/setup.sh`) finds Haxe code by syntactic shape: `.ast-grep/ast-grep run -p 'new $T($$$A)' -l haxe box2D`. Run it from the repository root. It is not a step of the lookup order; take it for two jobs. *A bulk edit by pattern*, instead of `sed -i`: `--rewrite '…'`, read the diff it prints, then apply with `-U`. *A question about the shape of code* that neither a symbol nor a string names — where code of a given shape occurs (it skips comments and strings). A pattern has to parse as a Haxe fragment on its own; when one finds nothing where text search does, look at it with `--debug-query=ast` and match by node kind instead. Grammar bugs are filed in the TSHX project.
- **Which search.** *Serena* — what a name means: declaration, references, implementations, a rename. *Text search* (`grep -rn`) — a literal string, comments, non-Haxe files, and the cross-check of Serena.
- **Lookup order.** Serena → text search, the first that answers. Read a file directly only once one of them has located the spot, and then only the range you need — never a whole source file to see what is in it.
- **Reading code.** The body of a function or a class — Serena `find_symbol` with `include_body`; what a file contains — `get_symbols_overview`; who uses a name — `find_referencing_symbols`, not a grep for the identifier.

## Checks
Run before pushing:

- `bash .github/scripts/check-commit-kinds-test.sh` — self-test of the commit-kind check.
- `bash .github/scripts/check-commit-kinds.sh origin/master..HEAD` — no commit of your branch mixes code and infrastructure.
- Every module must type on the three targets its consumers build for (the `build` job of CI runs the same):

```bash
for t in "--interp" "-hl /dev/null" "-js /dev/null"; do
  HAXE_STD_PATH=.haxe/std .haxe/haxe -cp . --macro "include('box2D')" --no-output $t || exit 1
done
```

- `bash test/run.sh` — the tests pass (the `build` job of CI runs them too).
- `bash openspec/check.sh` — the OpenSpec tree is valid with the pinned CLI: `openspec validate --all --strict` without errors or warnings, no main spec with the `TBD` Purpose of the archive, a `.openspec.yaml` in every active change, no project-local OpenSpec skills committed, no open task in the archive except `[human]` (the `openspec` job of CI runs it).

A change to behaviour comes with a test in `test/` that fails before it.

## Specs
`openspec/` holds this fork's own specs (`openspec/specs/`). Behaviour or rule changes go through `openspec/changes/`. A change is created only with `openspec new change <name>` (or the propose/ff skills), never by hand; `openspec/config.yaml` holds the rules its specs and tasks follow.

## Workflow
No pull requests: this fork is worked on solo. Work lives on branches and lands on `master` by rebase or merge; the only mandatory gate is green checks (see *Checks*) on the exact tree that lands. Work is scheduled by baton — load the `/baton` skill before filing or picking up an issue, or changing an issue's status, labels, `footprint` or blockers.

An issue runs the same seven steps, in order:

1. **OpenSpec change.** Branch `change/<ISSUE-KEY>-<openspec-name>` from `origin/master` — one task, one branch — and write the change under `openspec/changes/`. Skip the OpenSpec change — here and in step 3 — when the work is mechanical, i.e. nothing the project history needs a record of (docs, renames, config, a bug fix that returns behaviour to what a spec already states). Anything else that touches behaviour is not mechanical — the change is mandatory. A missing spec is never a reason to skip: when `openspec/specs/` does not yet cover the behaviour the task touches, the change adds that spec as a new capability. A skip is never silent: the report on the issue carries the line `OpenSpec skipped: <reason>`. An issue labeled `gate:spec` stops here: push the artifacts, post a short plan on the issue, add `needs-human`; continue once the maintainer swaps it for `spec:approved`.
2. **Implement** the tasks.
3. **Test.** Verify the implementation against the change, then sync its specs and archive it as the **last commit of the branch** (never a separate push to `master`), rebase onto current `master` and run the checks. Unless the task is trivial (mechanical, or a few obvious lines), review the whole branch diff with `/ai-brainstorm:ai-review` before running the checks. Follow the skill's rules for judge selection and fallback, and fix or rebut its findings until clean.
4. **Human QA — only if the change has it.** Steps only a human can do are written `- [ ] N.M [human] …` in `tasks.md`; agents never tick them. If there are any, post them on the issue as a checklist a human can follow cold, add `needs-human` and stop; continue once the maintainer removes the label. No `[human]` tasks → skip.
5. **Merge** into `master`: `git merge --ff-only` for a single commit or a short linear series, `git merge --no-ff` for a multi-commit change. Push `master`. If `master` moved since the checks ran, rebase and run them again first.
6. **Clean up**: delete the branch (local and remote) and its worktree.
7. **Set the issue done.**

The maintainer decides architecture and end-user behaviour, nothing else — steps 1 (`gate:spec`) and 4 are the only points where an agent waits for a human. Work without an issue: mechanical edits may go straight to `master`.
