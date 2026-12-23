# Changelog

## 1.0.13

- Bump the default `depwire-cli` pin from `1.29.3` to `1.29.4`. The Action runs
  only `parse`/`health`; the parser, graph format and health scoring are
  unchanged, so PR comments are expected to stay the same.
- CLI 1.29.4 gives the same output for the same code whatever the computer's
  language or time zone, and no longer cuts off long output from `whatif`,
  `security --fail-on`, `verify-change` and `query --json`. The Action does not
  use those commands.
- Upgrade to Action `v1.0.13` when released (or its release commit), and update
  any explicit `depwire-version` pin to `1.29.4`; older pins remain unchanged.

## 1.0.12

- Bump the default `depwire-cli` pin from `1.29.2` to `1.29.3`.
- Fix PR comments that could compare against a wrong base graph. The Action
  parses the PR branch and then the base branch in the same folder, and the
  CLI's saved parse cache could carry results from the first into the second:
  when the PR moved or deleted an imported file, changed `tsconfig.json` paths,
  or made a same-size edit after the first 4 KB of a file. CLI 1.29.3 compares
  files in full and parses everything again when the file list or path settings
  change. Health deltas and impact counts can therefore differ from `v1.0.11`
  on such PRs.
- The parser, graph format and health scoring are unchanged.
- Upgrade to Action `v1.0.12` when released (or its release commit), and update
  any explicit `depwire-version` pin to `1.29.3`; older pins remain unchanged.

## 1.0.11

- Bump the default `depwire-cli` pin from `1.29.0` to `1.29.2`. The Action runs
  only `parse`/`health`; neither CLI release changes the parser, graph or health
  scoring, so analysis results are unchanged.
- CLI 1.29.2 updates dependencies for security advisories, stops `depwire diff`
  from touching the working folder, and makes `security_scan` text repeatable.
- CLI 1.29.1 starts the MCP server when `depwire` runs with no subcommand on a
  non-interactive stdin.
- Correct the README: the staleness alert also covers patch releases.
- Upgrade to Action `v1.0.11` when released (or its release commit), and update
  any explicit `depwire-version` pin to `1.29.2`; older pins remain unchanged.

## 1.0.10

- Bump the default `depwire-cli` pin from `1.28.3` to `1.29.0`, including
  explicit unavailable values and error status in `verify_change` output.
  The Action uses `parse`/`health` and does not consume that output.
- Trigger the CLI staleness check on `cli-published` repository dispatches,
  while continuing to resolve the latest version from npm.
- Upgrade to Action `v1.0.10` when released (or its release commit), and update
  any explicit `depwire-version` pin to `1.29.0`; older pins remain unchanged.

## 1.0.9

- Bump the default `depwire-cli` pin from `1.28.2` to `1.28.3`, fixing a
  symlink bypass of the protected-directory guard in `connect_repo` on top of
  the command-injection fix introduced in CLI 1.21.1.
- Upgrade to Action `v1.0.9` when released (or its release commit), and update
  any explicit `depwire-version` pin to `1.28.3`; older pins remain unchanged.

## 1.0.7

- Bump the default `depwire-cli` pin from `1.20.1` directly to `1.21.2`.
  This includes the **command-injection RCE fix in CLI 1.21.1**: shell
  metacharacters in branch names, file names, and revision arguments could
  reach shell-based git invocations. PRs from forks can carry attacker-controlled
  branch names. The CLI now invokes git with argument arrays and no shell.
- **Users must bump their pin**: update the Action to `v1.0.7` when released
  (or its release commit), and update any explicit `depwire-version` override
  to `1.21.2`. Older Action tags and explicit CLI pins do not update themselves.
- Retain project-root output discovery and older-CLI fallbacks. Verified on
  1.21.2: monorepo source paths remain project-relative POSIX; empty parses
  exit 2 and produce a neutral "nothing to analyze" comment. Partial parses
  remain successful with a partial-graph warning. Graph format remains V2.
- Add a repeatable V2 integration fixture and crafted-branch regression check.
- CLI installation remains `npm install -g depwire-cli@<version>` from the
  registry. The new 1.21.2 git/local-source `prepare` build does not run here.
- Label the graph metadata file count as graph files, distinct from parsed files.

## 1.0.6

### Default CLI: depwire-cli 1.15.0 → 1.20.1

Raises the default `depwire-version` pin from `1.15.0` to `1.20.1`. Releases through
v1.0.4 shipped the pre-audit `1.9.2` parser, so users pinned to those versions are
jumping from `1.9.2` straight to `1.20.1`.

`1.20.1` is a remediation and accuracy release on top of `1.20.0` — dependency updates
(production advisories 10 → 0) and scanner advisory-reporting accuracy. The graph shape
is unchanged from `1.20.0` (formatVersion 2), so nothing else in the Action shifts.

What this changes in PR-impact comments:

- **More accurate blast radius, fewer phantom dependents** — the call-edge audit and
  graph fixes released in depwire-cli 1.16–1.20 remove fabricated call edges, so files
  no longer appear as affected when nothing actually depends on them.
- **Type-reference edges** (`references-type`, new in 1.17.0) are part of the graph and
  counted toward impact, so types used across files now show up as real connections.
- **TypeScript inheritance edges** are emitted as `inherits` (unified in 1.18.0); the
  action accepts both `inherits` and `extends` so older pinned versions keep working.
- **Block-scoped symbol ids** (`$bN` lexical paths, graph formatVersion 2 in 1.20.0) are
  rendered readably in the comment instead of leaking internal block paths.
- **Partial-graph warning** — when source files fail to parse, the comment now shows how
  many were excluded (per branch) instead of silently reporting on a partial graph.

### Action fixes

- `depwire parse` output is now read from the analyzed project path (1.20.0+ writes
  `depwire-output.json` next to the project root, not the working directory), fixing
  monorepo usage with the `path` input. The previous working-directory location is kept
  as a fallback for older pinned CLI versions.
- Directories with no parseable files are detected from the (now empty) graph — 1.20.0+
  exits 0 there instead of the exit code 2 the action previously relied on — so the
  neutral "nothing to analyze" comment is still posted.

### Staleness alert

A weekly scheduled workflow (`cli-staleness-alert`) compares the pinned default against
the npm `latest` dist-tag and opens or updates a single tracking issue when they differ
by a minor or more. Alert only: it never bumps the pin, publishes, or modifies the
repository. Scoped to `issues: write` with `GITHUB_TOKEN` only.

### Documentation

- README documents the default version, the `depwire-version` override, and the
  hard-pinned-per-release policy with automatic drift alerting.
