# pstack changelog

Changes to [pstack](https://github.com/cursor/plugins/tree/main/pstack), the plugin in cursor/plugins, grouped by the version in `pstack/plugin.json`.
Each entry covers the commits on main after the previous version up to the commit that set this version.
pstack itself keeps no changelog; this file is written from those commits.
It starts at the first version after 2026-10-20.

[日本語](CHANGELOG.ja.md)

## 0.15.51 - 2026-12-03

[Commits](https://github.com/cursor/plugins/compare/eb55343ae3a4...aa9d1dfec8a1)

### Added

- `/no-prose`: a new skill that audits agent-facing markdown (`AGENTS.md`, `CLAUDE.md`, `.cursor/rules/**`, `.cursor/skills/**`, and architecture docs). It deletes claims that code or checks already enforce, turns other enforceable rules into code, types, lints, or tests, and keeps the remaining prose only if it passes a blinded 3-arm ablation. The poteto-help recipes, the README, and the "Make it yours" guide list it. (#1422)
- The poteto-help recipes list `/reframe`. (#1422)

### Changed

- poteto-mode's Eval playbook: scale the eval to the change (skip full evals for mechanical fixes). Preregister the tasks, checks, and promote threshold, and run against an unchanged control arm, with a negative-control task and an ablation when they fit. Grade with deterministic checks first, and use a judge from another vendor only when needed. Pairwise judging swaps the A/B order and checks for a bias toward longer answers. Other additions: a baseline pilot, `k >= 2` trials when noise could flip the verdict, transcript checks for adherence and contamination, and blinded pairs for human-read output. (#1422)

## 0.15.50 - 2026-11-30

[Commits](https://github.com/cursor/plugins/compare/4d5593ed7f5d...eb55343ae3a4)

### Changed

- `/statechart`: the skill text is shorter and clearer. Behavior does not change. (#1389)

## 0.15.49 - 2026-11-28

[Commits](https://github.com/cursor/plugins/compare/9e278fe4d4ec...4d5593ed7f5d)

### Added

- `/statechart` checks Lean 4 proofs as well as TLA+ models. Give it `FILE.lean THEOREM`, and it draws the lemma dependencies and the proof tree as Mermaid in plain English. It marks unproven gaps, failing steps, native code, and custom axioms. (#1366)
  - The file must be pinned to Lean `v4.34.1`, or have no `lean-toolchain`.
  - `--view FILE` applies a plain-English view, and `--tactics` puts the raw tactic lines back into the proof boxes.
  - The toolchain is found through `LEAN_SYSROOT`, then `lean` and `lake` on `PATH`, then a pinned `mise` install.
  - `--tactics` exits 2 on a `.tla` input, and `--config` exits 2 on a `.lean` input.

## 0.15.48 - 2026-11-23

[Commits](https://github.com/cursor/plugins/compare/2dd5c0ccc5b2...9e278fe4d4ec)

### Changed

- `/reframe`: when a description could name more than one problem, it lists the two or three it could be, each with its term and the sign that tells it apart. It then teaches the words for the most likely one and says why. (#1326)

## 0.15.47 - 2026-11-23

[Commits](https://github.com/cursor/plugins/compare/0b46ec399d55...2dd5c0ccc5b2)

### Added

- `/reframe`: for when you cannot name what you are building. It starts from your files and your own words and gives 8 to 12 expert terms, ranked by how much each would change what you build. Each term is tied to the part of your description it names and to a real project whose link it checked. It borrows terms from two or three neighboring fields, says where each analogy breaks, and rewrites your description with the new words. It runs only when you type `/reframe`. (#1324)

## 0.15.46 - 2026-11-19

[Commits](https://github.com/cursor/plugins/compare/dd24b6707267...0b46ec399d55)

### Fixed

- `/statechart` runs on native Windows. It no longer starts `/bin/sh`, and it reads TLC output with `\r\n` line ends, which used to hide broken rules. (#1292)

## 0.15.45 - 2026-11-19

[Commits](https://github.com/cursor/plugins/compare/e58dd0436005...dd24b6707267)

### Changed

- The Gemini panel seat in arena, poteto-mode, and setup-pstack runs at `gemini-4-neon-xhigh`. setup-pstack moves a saved `gemini-4-neon-high` panel entry to xhigh. (#1284)

## 0.15.44 - 2026-11-19

[Commits](https://github.com/cursor/plugins/compare/2f87c854fe3e...e58dd0436005)

### Changed

- The Gemini panel seat moves from Gemini 4 Carbon to `gemini-4-neon-high`. setup-pstack moves other saved `gemini-4-*` panel entries to it. (#1283)

## 0.15.43 - 2026-11-16

[Commits](https://github.com/cursor/plugins/compare/bf0c7cd80abd...2f87c854fe3e)

### Added

- `poteto-mode/worker.md`: the rules every started agent keeps (who the operator is, the kickoff's bar is the whole bar, never ask a person a question, open PRs ready, the PR title and body shape). The first line of every kickoff points to it by absolute path. (#1249)

### Changed

- Model routing is Opus-first and capped at xhigh. (#1249)
  - Code, prose, and judgment: `claude-opus-5-5-xhigh-fast`. Trivial edits, swarm workers, and verification: `claude-opus-5-5-high-fast`.
  - Outside a panel, Fable 5.2 runs only when the user names it, or after two Opus 5.5 xhigh runs of the same brief fail. The "hardest tasks" role is retired.
  - No role runs above xhigh. Opus 5.5 always uses its `-fast` slug.
  - The arena cross-judge pool drops Fable, because it is the same vendor as Opus.
  - A second opinion and the show-me-your-work reviewer use another vendor's model.
  - setup-pstack writes `# defaults: 3`, offers three budgets (large, medium, small), and migrates older rule files on the next run.
- `reflect` is one short file with no subagents. It still never edits a skill under `plugins/cache/` and never opens a PR or pushes. (#1249)
- `architect` is a short brief: trace every touched system, sketch two shapes, pick one. A large or contested design goes to `arena`. (#1249)
- poteto-mode text is shorter. A matched playbook's steps go into the todo list first. Large, cross-cutting, or unattended work goes to figure-it-out. (#1249)
- Shorter texts for 14 principle skills, unslop, technical-writing, and the Opening a PR, Babysit, and multi-phase plan playbooks. unslop keeps its rule numbers. (#1249)
- arena's runner and cross-judge steps are shorter. (#1249)

### Removed

- The Orchestrate playbook. Program-scale work goes to figure-it-out. (#1249)
- `check-plan.mjs` and its test. (#1249)
- setup-pstack roles for reflect and architect runners. (#1249)

## 0.15.42 - 2026-11-14

Versions 0.15.37 to 0.15.41 were steps inside one pull request and never landed on main alone.

[Commits](https://github.com/cursor/plugins/compare/c742dd61706f...bf0c7cd80abd)

### Changed

- New default models: Fable 5.2, Opus 5.5, and Gemini 4 Carbon. Grok 4.7 is no longer a default. setup-pstack writes a defaults marker and moves old default values to the new ones. (#1236)
- `sharpen`: the rewritten prompt asks the agent to prototype any choice an experiment can settle and to recommend an option from what it saw. Product and preference choices stay with the user. (#1236)
- `why` is one short file. It answers from the commits and PR discussions behind the code, cites what the authors wrote, marks inferences, and says what the record does not answer. Its investigators, synthesizer, and references are gone. (#1236)
- `how` is one file that starts one read-only subagent. poteto-mode no longer runs `how`; the playbooks tell the agent to trace the code itself. (#1236)
- `recall` starts its own investigator for each source. (#1236)

### Fixed

- `/statechart` reports the spec's line and column when SANY cannot read it, in place of a Java stack trace. (#1236)
- `/statechart` ends an arrow from outside a parent state at the parent's border, so it no longer runs through the parent's title. (#1236)

## 0.15.36 - 2026-10-27

[Commits](https://github.com/cursor/plugins/compare/ab1f702ce8e8...c742dd61706f)

### Changed

- The Orchestrate playbook runs with the coordinator's own tools (Task for workers, the Project tracker and store for state, PR and CI subscriptions) in place of the orch CLI. (#1043)

### Removed

- The orch scripts and their tests. (#1043)

## 0.15.35 - 2026-10-27

[Commits](https://github.com/cursor/plugins/compare/164ced10fa57...ab1f702ce8e8)

### Changed

- poteto-mode restates the user's goal in the first message, briefs, PRs, and final reports. It backgrounds steers and resumes, chains fallbacks when the Task tool rejects a slug, and applies Explain the Number before measuring. (#986)
- Autopilot playbooks block a PR only for a problem that a run or a wrong doc line shows, push each finished unit, and give wording-only changes no verifier. Autopilot-stack is Autopilot-full without the merge. Stacked PRs are rebased onto their parent branch. (#986)
- `interrogate`: each finding must be proved by a run, and the lead keeps only findings a rerun confirms. (#986)
- `arena`: a rejected runner seat is dropped or replaced. The judge always comes from a model family other than the parent's; when none can run, the judge is skipped. (#986)
- `ketchup-video` subtitles each slide and measures holds from the file. (#986)
- `principle-explain-the-number`: write the decision before you run. (#986)

### Fixed

- A statechart test no longer fails on macOS when the killed worker is not reaped yet. (#981)

## 0.15.34 - 2026-10-26

[Commits](https://github.com/cursor/plugins/compare/7c7bde7033df...164ced10fa57)

### Fixed

- `/statechart` keeps qualified action names such as `C!Up` in property traces, so the report and the chart keep the loop of an INSTANCE action. (#982)

## 0.15.33 - 2026-10-26

[Commits](https://github.com/cursor/plugins/compare/b1a129891c49...7c7bde7033df)

### Changed

- `/statechart` is a TypeScript compiler: one command, `statechart SPEC.tla`, checks the model with TLC, draws the Mermaid statechart, and reports the shortest path to each broken rule. A POSIX launcher picks Node 22.18+, Bun 1.1.5+, or Deno 2.0+, with no build step. The chart-to-TLA+ skeleton, the code audit against a spec, and the fixed marks are gone. (#977)
- The Claude Code install section says that Claude Code does not auto-update plugins from third-party marketplaces, and how to turn it on. (#806)

### Fixed

- `reflect` never writes into the plugin cache, where an update dropped the edits. It copies a cached skill to `.cursor/skills/` or `~/.cursor/skills/`, shows the destination before approval, and never opens a PR or pushes. (#800)
- watch-pr tells a fork's head apart from a same-named branch when it finds a stack, and caps polling sleeps at the deadline. (#801, #802)
- check-plan reads inline code spans with two or more backticks. (#803)
- orch prefers the open PR of a branch over its closed or merged history. (#804)
- worktree-audit works with GNU `stat` and `date` (Linux, Homebrew gnubin). (#805)
- swarm's Phase A is numbered 1 to 4, and Phase D no longer points at a missing table. (#807)

## 0.15.32 - 2026-10-23

[Commits](https://github.com/cursor/plugins/compare/642289e6b1eb...b1a129891c49)

### Added

- `/ketchup-video`: the `/ketchup` catch-up as a short silent video of slides, with the calls waiting on you as text under it. (#797)

### Changed

- Generated verify skills tell the agent to read each model-check result with `/statechart`. (#794)

## 0.15.31 - 2026-10-23

[Commits](https://github.com/cursor/plugins/compare/eb4db2b55b2b...642289e6b1eb)

### Changed

- `/statechart` renders PNGs with Pele and resvg in place of the Mermaid CLI, and installs TLC with mise when `TLA2TOOLS` is not set. (#791)
- `/statechart` checks each rule with one TLC worker per CPU, then rechecks a broken rule with one worker to get the shortest, stable paths. Each PROPERTY gets its own TLC run. (#776)
- With `--against`, each story says whether the agreed spec already lists the bug. With `--fixed` or `--against`, conditions that no comment ties to a file and line are listed. (#776)
- New `--config`, `--fixed-config`, and `--against-config` options. (#776)

### Fixed

- `/statechart` stops in place of giving a silent wrong answer when the label map reads a variable the other model does not have, and marks a rule the agreed config does not check as "not checked". (#776)
- `/statechart` keeps its work when TLC throws while reporting, and copies files into place on filesystems that cannot rename into the output folder. (#776)
- A rule listed as both INVARIANT and PROPERTY is checked once. (#776)

## 0.15.30 - 2026-10-21

[Commits](https://github.com/cursor/plugins/compare/88d47514b82e...eb4db2b55b2b)

### Added

- `/statechart`: draws a TLA+ model as a Mermaid statechart. TLC checks the reader's rules as invariants, each state is marked as working or broken, and each counterexample class is drawn as a numbered path. (#741)
</content>
