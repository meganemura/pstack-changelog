# AGENTS.md

Context for agents that work in this repository.

## What this is

A changelog for [pstack](https://github.com/cursor/plugins/tree/main/pstack), the plugin in cursor/plugins.
pstack keeps no changelog of its own. This repository writes one entry per version of `pstack/plugin.json`, in English (`CHANGELOG.md`) and in Japanese (`CHANGELOG.ja.md`).
A scheduled task runs the steps below once a day and pushes to `main` directly. No pull request.

## Steps

1. Clone cursor/plugins outside this repository: `git clone --filter=blob:none --no-checkout https://github.com/cursor/plugins.git <dir>`.
2. Run `bin/pending-versions <dir>`. It prints each version that `CHANGELOG.md` does not have yet: the date, the compare link, and the pstack commits in it. `no new version` means there is nothing to do: stop.
3. For each version, read the commits: `git -C <dir> show --stat <commit> -- pstack/` and the diff when the message is short. Do not use the GitHub API on cursor/plugins.
4. Add one entry per version at the top of both files, newest first, in the shape of the entries already there:
   - `## <version> - <date>`, then the `[Commits](<compare link>)` line (`[コミット](...)` in Japanese).
   - `### Added`, `### Changed`, `### Fixed`, `### Removed` (`追加`, `変更`, `修正`, `削除`), only the ones that have items.
   - One bullet per change a pstack user can notice, ending with the PR number, such as `(#1366)`. Leave out the version bump itself, the regenerated harness tree, and test-only changes unless they fix a test a user runs.
   - When versions are skipped on main (such as 0.15.37 to 0.15.41), say so under the heading.
5. Commit both files in one commit, `Add pstack <version>` (or `Add pstack <first> to <last>`), and `git push origin main`.

## Rules

- Write `CHANGELOG.md` in plain English. Write `CHANGELOG.ja.md` in short, plain Japanese that a middle-school student can read; one entry says the same things in both files.
- Describe only what the commits say or the diff shows. Do not guess.
- Never write a requester's name, an attribution line, a `Claude-Session` line, or a link to a project or chat in a commit or a file.
- Do not write or run Python.
