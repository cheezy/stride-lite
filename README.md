# Stride Lite

A lightweight companion plugin to [Stride](https://www.stridelikeaboss.com) — produces Stride-shaped **goal and task markdown documents on disk** from a free-text prompt plus an optional requirements directory. No API calls, no kanban setup, no auth files. Just markdown.

Stride Lite is useful when you want the Stride field discipline (acceptance criteria, key files, pitfalls, testing strategy, dependencies) without committing to the full Stride server workflow. The documents it produces can be reviewed, edited, or later submitted to a real Stride deployment by hand or by tooling — but this plugin never does so itself.

## Installation

Stride Lite is currently Claude Code only. It is listed in the [`stride-marketplace`](https://github.com/cheezy/stride-marketplace) catalog (`/plugin marketplace add cheezy/stride-marketplace`, then `/plugin install stride-lite@stride-marketplace`), and the manual install below works as well.

```bash
git clone https://github.com/cheezy/stride-lite.git ~/dev/stride-lite
```

Then symlink the plugin into your Claude Code plugin directory (or run `./install.sh` from the checkout to copy it there instead):

```bash
ln -s ~/dev/stride-lite ~/.claude/plugins/stride-lite
```

Both methods ship the `hooks/` enforcement layer (`hooks.json` plus the cross-platform `stride-lite-hook.sh`/`.ps1` scripts). Note that these hook scripts execute shell commands you author yourself in your project's `.stride_lite.md` — see [Cross-platform hook enforcement](#cross-platform-hook-enforcement-v090) for details.

Restart Claude Code (or run `/plugin reload`) so the loader picks up the new commands.

After install, three slash commands are available:

- `/stride-lite:create-goal <prompt>` — produces a goal directory with one `goal.md` plus one `taskN.md` per child task.
- `/stride-lite:create-task <prompt>` — produces a single task markdown file.
- `/stride-lite:init [--force]` — scaffolds a project-local `.stride_lite.md` config file with the hook sections.

## Commands

### `/stride-lite:create-goal`

Decomposes a free-text prompt into a goal plus **1–8 child tasks** (capped at 8 — larger initiatives should be split into multiple invocations) and writes them to disk.

```bash
/stride-lite:create-goal "Add real-time notifications for board comments"
```

Output (with both flag defaults):

```
docs/implementation/PENDING/add-real-time-notifications-for-board-comments/
  goal.md
  task1.md
  task2.md
  task3.md
  ...
```

Override the requirements directory:

```bash
/stride-lite:create-goal "Add notifications" --requirements-dir docs/specs
```

Override the output base:

```bash
/stride-lite:create-goal "Add notifications" --output-dir build/goals
```

Both flags together:

```bash
/stride-lite:create-goal "Add notifications" --requirements-dir docs/specs --output-dir build/goals
```

### `/stride-lite:create-task`

Renders a single task — no goal wrapper, no children. Useful for one-off changes that don't warrant a multi-task decomposition.

```bash
/stride-lite:create-task "Fix the typo in the login button label"
```

Output (with both flag defaults):

```
docs/implementation/PENDING/tasks/fix-the-typo-in-the-login-button-label.md
```

The single-task file lives at `<output-dir>/tasks/<slug>.md` — a sibling of any goal directories produced by `/stride-lite:create-goal`. The same flag defaults apply.

### `/stride-lite:init`

Scaffold a project-local `.stride_lite.md` config file in the current working directory with four canonical sections: an email field, plus `before_task`, `after_task`, and `after_goal` hook sections. As of **v0.9.0** the hook sections are **auto-fired by Claude Code's PreToolUse/PostToolUse harness** via `hooks/hooks.json`: `before_task` runs immediately before the `stride-lite:task-explorer` Agent dispatch, `after_task` runs immediately before the `stride-lite:task-reviewer` Agent dispatch, and `after_goal` runs immediately after the goal.md `Edit`/`Write` that appends `## Completion Summary`. The shape matches the full Stride plugin's `.stride.md` so your snippets transfer across plugins.

```bash
/stride-lite:init
```

Output:

```
.stride_lite.md
```

Refuses to clobber an existing `.stride_lite.md` unless you pass `--force`:

```bash
/stride-lite:init --force
```

After writing, the command prints a multi-line message listing the four sections to fill in. `/stride-lite:init` is optional — `/stride-lite:create-goal` and `/stride-lite:create-task` work without ever invoking it.

## Flags

| Flag | Default | Description |
|---|---|---|
| `--requirements-dir <path>` | `docs/requirements` | Directory whose contents are concatenated and prepended as context for the decomposer. Missing directories are non-fatal — the decomposer works from the prompt alone and notes the absence in `decomposition_notes`. |
| `--output-dir <path>` | `docs/implementation/PENDING` | Base directory for written artifacts. Goal directories land at `<output-dir>/<slug>/`; single-task files land at `<output-dir>/tasks/<slug>.md`. Collisions are resolved with `-2`, `-3`, ... suffixes — existing files are never overwritten. |

Both flags accept relative or absolute paths. The output base is created with `mkdir -p` if it does not exist.

## Subagents

In addition to the three slash commands, stride-lite ships subagents that you can dispatch directly via Claude Code's `Agent` tool.

### `stride-lite:task-enricher`

Fills in the empty sections of a sparse task markdown file. `create-decomposer` writes task files from a prompt with no codebase access, so `## Key files`, `## Patterns to follow` and `## Testing strategy` are guesses by construction — and a hand-written task file may have nothing in them at all. The agent detects which of the eleven derivable sections are empty or `- (none)`, explores the codebase to ground them in real files, and rewrites **only those sections** in place.

Invoke it via Claude Code's `Agent` tool with `subagent_type: stride-lite:task-enricher` and the task-file path as the prompt:

```
Dispatch stride-lite:task-enricher on docs/implementation/PENDING/add-notifications/task2.md
```

**Hooks do not fire on a hand-run dispatch.** The `.stride_lite.md` hooks fire on the explorer and reviewer dispatches, not this one — see [Cross-platform hook enforcement](#cross-platform-hook-enforcement-v090).

After it runs, the previously-empty sections carry grounded content and everything else is byte-identical — including the title, `## Description`, `## Why` and `## What`, which are intent and are never touched, and any section that already had content, which is somebody's decision and is left alone.

**Nothing is appended.** Unlike task-explorer, this agent adds no section; it only fills bodies under headings the template already rendered. A fully-populated task file makes it report "not sparse" and exit without writing at all.

### `stride-lite:task-explorer`

Enriches a generated task markdown file with concrete codebase context. The agent takes the task-file path as input, parses the `## Key files`, `## Patterns to follow`, `## Where`, and `## Testing strategy` sections, runs read-only codebase exploration (Read each key_file, Grep for patterns, Glob for related tests), and appends an `## Exploration Report` section to the bottom of the input file with the findings.

Invoke it via Claude Code's `Agent` tool with `subagent_type: stride-lite:task-explorer` and the task-file path as the prompt:

```
Dispatch stride-lite:task-explorer on docs/implementation/PENDING/add-notifications/task1.md
```

**Hooks do not fire on a hand-run dispatch.** Your `.stride_lite.md` `## before_task` section runs only while `stride-lite-workflow` is driving a goal — see [Cross-platform hook enforcement](#cross-platform-hook-enforcement-v090). The dispatch itself proceeds normally.

After it runs, the input file gains a new `## Exploration Report` section at the bottom containing File state per key_file, Pattern matches, Related tests, and Implementation notes. All prior sections of the task file (Description, Why, What, Where, Acceptance criteria, etc.) remain byte-equivalent to the pre-run state.

**Re-runs replace in place.** Dispatching the agent a second time against the same file does NOT append a duplicate section or use a numeric discriminator like `## Exploration Report 2` — it slices from the existing `## Exploration Report` heading through EOF and overwrites with the freshly-generated content. The contract assumes the report is always the last section in the file; if you've manually added content below it after a prior run, the agent will refuse to mutate and surface a clear error.

### `stride-lite:task-reviewer`

Reviews code changes against a task markdown file's acceptance criteria, pitfalls, patterns, and testing strategy — the equivalent of the full Stride plugin's task-reviewer, adapted for the file-based contract. The agent takes the task-file path (required) plus an optional `diff_range` (defaults to `HEAD` = working-tree vs HEAD), captures the diff via `git diff <range>`, evaluates each acceptance criterion against the diff (met / not_met with file:line evidence), checks pitfall avoidance and pattern compliance and testing-strategy coverage, and appends a `## Review Report` section to the bottom of the input file with a prose summary line, a categorized issue list (Critical / Important / Minor), a per-acceptance-criterion table, and an embedded structured JSON block matching the stride task-reviewer's `reviewer_result` schema for downstream tooling.

Invoke it via Claude Code's `Agent` tool with `subagent_type: stride-lite:task-reviewer` and the task-file path (and optional diff range) as the prompt:

```
Dispatch stride-lite:task-reviewer on docs/implementation/PENDING/add-notifications/task1.md
```

**Hooks do not fire on a hand-run dispatch.** Your `.stride_lite.md` `## after_task` section runs only while `stride-lite-workflow` is driving a goal — see [Cross-platform hook enforcement](#cross-platform-hook-enforcement-v090). The dispatch itself proceeds normally.

After it runs, the input file gains a new `## Review Report` section at the bottom. All prior sections remain byte-equivalent.

**Re-runs replace in place** — same contract as task-explorer. Dispatching the agent a second time slices from the existing `## Review Report` heading through EOF and overwrites.

### `stride-lite:hook-diagnostician`

Turns a failed hook into a triage. When a `.stride_lite.md` hook returns non-zero, the harness emits a structured failure JSON — which hook, which command, its exit code, the last 50 lines of its stdout and stderr, what had already passed, and what never ran. This agent parses that payload, splits combined output at tool boundaries, classifies each issue by severity, and returns a fix plan ordered by what blocks what rather than by what printed first.

Invoke it via Claude Code's `Agent` tool with `subagent_type: stride-lite:hook-diagnostician` and the failure JSON as the prompt:

```
Dispatch stride-lite:hook-diagnostician on {"hook":"after_task","status":"failed","failed_command":"npm test", ...}
```

**It diagnoses; it never fixes.** Its tool grant is `Read, Grep, Glob` — no Bash, no Edit, no Write — so it cannot re-run the failing command, apply a fix, or touch a file. A blocking hook failure is still blocking after a diagnosis: the workflow still stops and you still decide.

**It is not a lifecycle step.** Unlike the three task subagents above, it is dispatched on demand when a hook fails. The workflow does this for you on the `before_task` and `after_task` blocking paths; on the advisory `after_goal` path it is optional.

**Ecosystem-agnostic.** `.stride_lite.md` hooks are whatever shell you wrote, so the agent identifies tools from the shape of their output rather than assuming a language. When it cannot recognize a tool it says so instead of guessing.

**Convention when using the three task subagents:** run `stride-lite:task-enricher` FIRST if the task file has empty sections (it grounds them, and adds no section of its own), then `stride-lite:task-explorer` (during planning, before implementation), and `stride-lite:task-reviewer` LAST (after implementation). Both reports can coexist on the same file — Exploration above, Review at the bottom. If you reverse the order (reviewer first, explorer second), the explorer's "always last" contract from v0.6.0 will refuse to mutate; remove the Review Report manually and re-run explorer to recover.

**Bash scope:** task-reviewer's tool list includes `Bash` (the only stride-lite agent that has it) so it can run `git diff` / `git log` to capture the change set. Bash is explicitly scoped to read-only git commands only — no `mix test`, `npm run`, `curl`, no mutating git operations (`commit`/`push`/`checkout`/`reset`).

## Workflow

Added in **v0.8.0** and hardened with harness-enforced hook execution in **v0.9.0**, the `stride-lite-workflow` skill is the file-based equivalent of the full Stride plugin's `stride-workflow` orchestrator. It walks a goal directory through the eight-step task lifecycle, dispatching the three task subagents at the right moments while Claude Code's PreToolUse/PostToolUse harness auto-fires the three `.stride_lite.md` hooks at the corresponding intercept points.

### Cross-platform hook enforcement (v0.9.0+)

`hooks/hooks.json` registers two handlers with Claude Code: a **PreToolUse** matcher on `Agent` dispatches and **PostToolUse** matchers on `Edit` and `Write`. Both routes call `hooks/stride-lite-hook.sh`, which dispatches by trigger condition:

| Trigger | Phase | Matcher | Detection | Section run | Blocking? |
|---|---|---|---|---|---|
| Step 3 task-explorer dispatch | PreToolUse | `Agent` | `tool_input.subagent_type == "stride-lite:task-explorer"` | `## before_task` | yes (exit 2 blocks the dispatch) |
| Step 6 task-reviewer dispatch | PreToolUse | `Agent` | `tool_input.subagent_type == "stride-lite:task-reviewer"` | `## after_task` | yes (exit 2 blocks the dispatch) |
| Step 8 final-task goal.md write | PostToolUse | `Edit` or `Write` | file path ends in `goal.md` AND body contains `## Completion Summary` | `## after_goal` | no (advisory — PostToolUse cannot roll back the write) |

On native Windows (no `OSTYPE`, `COMSPEC` set), `stride-lite-hook.sh` delegates to the behavior-equivalent `stride-lite-hook.ps1` (PowerShell 5.1+). Both scripts read `.stride_lite.md`, parse the first fenced ` ```bash ... ``` ` block under the named section, and execute each line one at a time — silently no-oping on missing file / missing section / empty block.

**Hooks fire only inside a workflow run.** The `stride-lite-workflow` skill writes an activation marker at `.stride-lite/.orchestrator_active` when it starts driving a goal and clears it on every exit path. The hook scripts check for a *fresh* marker (written within the last 4 hours) before running any section; with no marker, a stale one, or an unreadable one they run nothing and exit 0.

That is what keeps a **standalone** dispatch inert. Dispatching `stride-lite:task-explorer` or `stride-lite:task-reviewer` against a single task file by hand — which this README documents as a supported way to use the subagents — no longer fires your `before_task` / `after_task` commands, so your test suite does not run behind your back. The dispatch itself always proceeds: a missing marker makes the hook decline to *act*, never to let the call through.

The marker is a **coordination mechanism, not a security boundary** — any local process can write it, so nothing should rely on it for authorization. Set `STRIDE_LITE_ALLOW_DIRECT=1` to bypass the gate entirely when debugging or in CI; no shipped file sets it.

**Injected environment.** Each hook command runs with `HOOK_NAME`, `TASK_FILE`, `TASK_NUMBER`, `TASK_TITLE`, `GOAL_DIR`, `GOAL_FILE`, `GOAL_SLUG`, `GOAL_TITLE` and `AGENT_NAME` exported into its environment, derived from the task and goal markdown the hook was fired against — there is no server, so nothing is fetched. `before_task` and `after_task` carry the full set; `after_goal` carries the `GOAL_*` keys and leaves the `TASK_*` keys and `AGENT_NAME` empty, because it is a goal-level event with no single task or agent dispatch behind it. Anything the executor cannot derive is exported as the empty string rather than raising an error, and paths resolving outside the project directory are refused. Values are exported, never interpolated into the command text, so a task title containing shell metacharacters is inert data. Both scripts export the identical key set under the identical rules: `test/smoke.sh` diffs the key set out of each script's real call sites, and — where PowerShell is available — drives the `.ps1`'s own derivation functions through the same fixtures as the bash stage to check the rules match.

````markdown
## after_task

```bash
echo "Finished task $TASK_NUMBER of $GOAL_SLUG: $TASK_TITLE"
```
````

Invoke it via Claude Code's Skill tool with the goal-directory path as input:

```
Activate stride-lite-workflow on docs/implementation/PENDING/add-notifications/
```

**The eight-step loop**, run for each incomplete task in the goal directory (numeric `taskN.md` order):

1. **Select the next task** — first `taskN.md` without a `## Completion Summary` section
   - **Step 1a — enrichment check** — if `## Key files`, `## Acceptance criteria`, `## Verification steps` or `## Testing strategy` is empty or `(none)`, dispatch `stride-lite:task-enricher` to ground them in the real codebase before anything reads the file. A task whose four gate sections are already populated skips it entirely.
2. **Run the `## before_task` hook** from `.stride_lite.md` (blocking — non-zero exit stops the workflow)
3. **Dispatch `stride-lite:task-explorer`** against the task file (appends `## Exploration Report`) — **gated by the complexity decision matrix** (see below)
   - **Step 3a — plan the implementation** — an in-context outline for `medium` and `large` tasks only; dispatches nothing and writes nothing
4. **Implementation** — the workflow agent makes code changes per the task's acceptance criteria, patterns, and exploration findings
5. **Run the `## after_task` hook** from `.stride_lite.md` (blocking — typically the place for `mix test`, `npm run lint`, etc.)
6. **Dispatch `stride-lite:task-reviewer`** against the task file with the working-tree diff (appends `## Review Report`) — **gated by the same matrix row resolved at step 3**
   - **Step 6a — manual & exploratory testing** — optional and gated: runs only when the task lists manual tests, the `stride-exploratory-testing` plugin is available, and the user gave an authorized-and-non-production affirmative at step 0. Maps each manual test to a charter and dispatches `stride-exploratory-testing:explorer` once per charter, with an explicit session budget. Any gate closed is a clean skip that fails nothing
   - **Step 6b — harden findings into regression checks** — optional and gated on step 6a having returned convertible findings and `/stride-exploratory-testing:harden` being available. Drafts land staged under `.exploratory/checks/`, outside the test tree; a draft is never reported as passing, because `/harden` holds no test runner
   - **Step 6c — deep security-considerations review** — optional and gated on the task listing at least one real security consideration (the `- (none)` placeholder does not count), the `stride-security-review` plugin being available, and this session being able to dispatch its agent. Dispatches `stride-security-review:security-reviewer` in explicitly-declared considerations mode and captures one verdict per consideration. Unlike steps 6a and 6b it runs on **every** review iteration, and any `partial` or `unmitigated` verdict loops back to implementation under the existing `max_review_iterations` cap rather than adding a new one
7. **Review-loop decision** — parse the review's status: `approved` → continue; `changes_requested` → loop back to step 4, under a ceiling of **two rounds** (`max_review_iterations`, clamped at two; a lower value is honoured). **Round two must be earned**: it runs only when a fix changed a code path (not documentation, a test or a comment), or round one reported a `critical`, a security finding or a 6a/6c escalation; otherwise the fixes are recorded in the Completion Summary and the task completes on round one's review. Reaching the ceiling is not one unconditional stop: remaining `important` and `minor` findings are recorded in the Completion Summary and the task completes, while a `category: "security"` finding or an outstanding 6a/6c escalation still stops the drive with the review surfaced. A `critical` gets exactly one further round scoped to it and then stops if it still stands — one extra round for the whole task, never one per pass. A round whose findings are every one of them `cosmetic` buys no further round, but only when each entry is a real-boolean `cosmetic` on a non-security `minor`; any other entry voids that branch and the round loops
8. **Completion summary + archive move** — append `## Completion Summary` to the task file, ending in a `### Workflow telemetry` subsection that records all ten loop steps as dispatched or skipped, with a duration where one was measured and a reason naming the rule where one was not. Every step is recorded every time — an omitted step and a skipped step look identical otherwise, and only one of those is a shortcut. If this was the final task in the goal (no `task(K+1).md` exists), also append `## Completion Summary` to `goal.md`, run the `## after_goal` hook, and (as of **v0.10.0**) move the goal directory from `PENDING/` to `IMPLEMENTED/` (skipped with a warning if `after_goal` failed or the goal isn't under `/PENDING/`)

**Decision matrix.** Steps 3, 3a and 6 are gated on two values the task file already carries — its `Complexity:` and the number of distinct entries in its `## Key files` section, counting table rows and list items alike:

| Complexity | Key files | Explore | Plan | Review |
|---|---|:---:|:---:|:---:|
| `small` | 0–1 | skip | skip | skip |
| `small` | 2 or more | yes | skip | yes |
| `medium` | any | yes | yes | yes |
| `large` | any | yes | yes | yes |
| absent or unrecognized | any | yes | yes | yes |

Step 1a runs before the matrix is resolved, deliberately — the matrix counts `## Key files`, and a sparse file would resolve to `skip-all` on a task that is about to gain five of them.

So a one-line typo fix costs no agent dispatches, while anything touching two or more files is always reviewed. An unreadable signal falls through to the full path — absence of evidence is not evidence of a small task. Because the `.stride_lite.md` hooks auto-fire on the two dispatches, a skipped dispatch also skips its hook; every skip is recorded by name and reason in the task's `## Completion Summary`, so it stays auditable after the fact.

The skill never POSTs to any API — it's a file-only orchestrator wrapping the existing surface (create-goal, create-task, init, task-enricher, task-explorer, task-reviewer). See `skills/stride-lite-workflow/SKILL.md` for the full contract.

### Ending a session, and why nothing here refuses one

<!-- canon:stop-hook-capability v1 -->

**Canon-governed — entry `stop-hook-capability` in `stride/docs/port-canon.md`.**
This is where this port records how its runtime ends a session; a change to what
that rule obliges moves the canon entry's version and the anchor above together.

Claude Code, the only runtime this plugin targets, *can* be refused a session
end: it fires `Stop`, and a hook that writes a decision document to stdout is
honoured. The capability is there. **This port ships no stop gate anyway**, and
the reason is worth stating plainly rather than leaving as an apparent oversight:
the gates elsewhere in the fleet refuse on one condition — a task was completed
and claimable work is still queued behind it — and neither half of that condition
has a signal here. Stride Lite writes markdown and makes no API calls, so there
is no Ready column to ask about and no completion record for a gate to read.

**The same emptiness settles a second fleet rule — the stdout-preservation
guard.** Elsewhere the fleet refuses a
Stride API curl that hides its own response, because there the response is what a
task's per-file diff gets parsed out of — conceal it and the diff is dropped with
no error to notice. There is no such curl here to guard. This plugin POSTs to
nothing, so no response passes through it, and a rule about preserving one has no
subject in this repository. That is a narrower claim than the stop gate's: the
gate is absent for want of a *condition* to refuse on, while the guard is absent
for want of the *traffic* it would inspect. Both reopen together, and on the same
trigger — if this plugin ever learns to talk to a board, it acquires a response
worth preserving in the same change that gives it a queue worth gating.

So the absence is a missing *condition*, not a missing capability — which is why
it is not the kind of structural incapability that would put this rule outside
what this port owes. Should this plugin ever learn to track work it has handed
on, the runtime side is already available and the gate becomes worth building.
The rule's scope is the canon's to record; what belongs here is the fact it rests
on.

## Output layout

With both defaults left in place, every invocation lands under `docs/implementation/PENDING/`. Goals stay there while they are in flight; once `stride-lite-workflow` finishes a goal, its directory is moved to a sibling `IMPLEMENTED/` archive:

```
docs/
  implementation/
    PENDING/
      add-notifications/         ← goal directory in flight (from /stride-lite:create-goal)
        goal.md
        task1.md
        task2.md
        ...
      tasks/                     ← single-task sibling directory (not moved by the workflow)
        fix-typo-login-button.md ← from /stride-lite:create-task
        bump-deps.md
        ...
    IMPLEMENTED/                 ← archive populated by stride-lite-workflow's terminal move
      refactor-auth/             ← moved here after every task and goal.md got a Completion Summary
        goal.md
        task1.md
        ...
```

`goal.md` and each `taskN.md` are plain markdown — readable in any editor, reviewable in any PR, diffable in `git log`. The structure mirrors the Stride goal/task field contracts so the docs can be hand-copied (or scripted) into a Stride board later without reformatting. A task that belongs to a goal already on the board also needs `parent_goal` in its create request; "When the task belongs to a goal already in Stride" in `skills/stride-lite-create-task/SKILL.md` has the rules.

The terminal PENDING → IMPLEMENTED move (added in **v0.10.0**) is performed by the workflow skill itself, after the `## after_goal` hook fires and before exit. It prefers `git mv` when the goal directory is git-tracked (preserves history); falls back to plain `mv` otherwise. Collisions on `IMPLEMENTED/<slug>/` resolve with `-2`, `-3`, … suffixes per `lib/resolve_output_path.md`'s semantics, so the archive never overwrites. Goals living outside `/PENDING/` (e.g., a custom `--output-dir` was used) are left where they are with a warning. Single-task files under `PENDING/tasks/` are NEVER moved — only goal directories.

## What this plugin does NOT do

- **No Stride API calls.** Stride Lite writes markdown to disk. It does not POST, claim, complete, or interact with any kanban server.
- **No `.stride_auth.md` or `.stride.md` required.** Those files are for the full Stride plugin. Stride Lite needs neither, and it never reads or writes `.stride/` — its own activation marker lives in `.stride-lite/`, so both plugins can be installed in one project.
- **No server-mediated lifecycle.** The full Stride plugin runs `.stride.md` hooks against a kanban server lifecycle (claim → doing → review → done). Stride Lite has no server interaction — but as of v0.9.0 the `hooks/` enforcement layer auto-fires the three `.stride_lite.md` hooks (`before_task`, `after_task`, `after_goal`) directly from Claude Code's PreToolUse/PostToolUse harness at the corresponding intercept points in the workflow skill's file-based loop.
- **No Codex/Cursor/Continue support currently.** Claude Code only, installed from the `stride-marketplace` catalog or manually. Multi-harness support is slated for later releases.

## Security

`.stride_lite.md`'s three hook sections contain shell commands **you** wrote, and
the plugin runs them verbatim with your privileges. It never validates, wraps or
rewrites them — the same trust model as a `Makefile` or a git hook. Treat write
access to `.stride_lite.md` as equivalent to write access to a git hook, and
review it as you would any script a repository asks you to run.

[`SECURITY.md`](SECURITY.md) documents the full threat surface: what executes and
when, why the activation marker is a coordination signal rather than an
authorization one, how the three optional cross-plugin dispatches are gated, and
where to report a vulnerability.

## Running the hook test suites

The hook scripts ship with dedicated test suites covering the section executor,
the derived environment, the two structured JSON shapes and the activation-marker
gate:

```
bash hooks/test-stride-lite-hook.sh
pwsh hooks/test-stride-lite-hook.ps1
```

Both run with no setup, touch nothing outside a temporary sandbox, and make no
network requests. Each exits non-zero if any assertion fails and prints the
failing case.

The bash suite's cross-platform stage runs the same fixtures through both
executors and compares the emitted JSON. Where neither `pwsh` nor `powershell`
is on `PATH` it reports a **SKIP with a reason** rather than passing silently, so
an absent run is never mistaken for a passing one. The PowerShell suite skips its
section-executor cases the same way when `bash` is absent, since the `.ps1` runs
each `.stride_lite.md` command through `bash`.

These are separate from `test/smoke.sh`, which covers the plugin's surface —
templates, agent contracts, the workflow skill, and the hook script's routing and
env injection through full subprocess runs:

```
bash test/smoke.sh
```

The division is deliberate: `test/smoke.sh` owns whether the script routes and
exports correctly end to end; the hook suites own whether each function handles
its own edge cases. Neither re-asserts the other's cases.

## License

MIT — see [LICENSE](LICENSE) for details.
