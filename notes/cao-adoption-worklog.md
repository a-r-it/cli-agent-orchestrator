# CAO adoption worklog (a-r-it fork)

> **Personal working notes — do NOT submit upstream.** Lives only on the `dev` branch
> of the `a-r-it` fork. PR branches are cut from `upstream/main`, so this file never
> appears in a PR diff. Keep fork `main` as a clean mirror of `upstream/main`.
>
> Companion to Kai's persistent memory at
> `~/.claude/projects/-Users-andross-Projects-codex/memory/project_adopt_cao.md`
> and the eval log committed in the `codex` repo at
> `todo/evaluation/cao-acceptance-test.md`. If this file and memory disagree, trust
> whichever is newer (check dates).

## Why we're here

We (Andrew + Kai) evaluated building "synapsa" — a local Claude↔Codex bridge. Found
**awslabs/cli-agent-orchestrator (CAO)** already does it and more (Apache-2.0, Python/uv,
local accountless multi-CLI orchestration). **Decision: adopt CAO, stop building.**
Live-tested 2026-06-02: Claude autonomously launches/steers/observes a Codex agent,
two-way round-trip works. User requirement = "Claude reliably launches/steers/observes/
collects work from Codex" → CAO wins. (We give up codex-agent's protocol-level shared
Codex thread; accepted.)

Fork: https://github.com/a-r-it/cli-agent-orchestrator — `origin`=fork, `upstream`=awslabs.

## Dev environment (from DEVELOPMENT.md)

```bash
cd ~/Projects/cli-agent-orchestrator
uv sync                                                   # venv + deps + dev tools
uv run cao --help                                         # run CLI from THIS source (not the pip pkg)
uv run pytest test/ --ignore=test/e2e -m "not integration" -v   # baseline unit tests (should be green)
uv run black src/ test/ && uv run isort src/ test/ && uv run mypy src/   # quality gates CI enforces
```
Note: `uv run cao` runs the fork's source. The globally-installed `cao`
(`~/.local/share/uv/tools/cli-agent-orchestrator/...`) is a SEPARATE, older copy — don't
confuse the two when testing edits.

## Item 1 — tmux observation UX (SOLVED, verified)

**Symptom:** observing an inline-rendering agent (Codex, `alternate_on=0`) under tmux on
macOS — two-finger trackpad scroll made it impossible to type.

**Root cause:** with `mouse off`, **Terminal.app** (not tmux) converts the scroll into
arrow-key escape sequences; the inline prompt reads them as history-recall and pulls the
previous input into the field.

**Fix:** `set -g mouse on` — nothing else. Once mouse is on, tmux's own default
`WheelUpPane` (tmux 3.x) handles it correctly:
```
if-shell -F "#{||:#{alternate_on},#{pane_in_mode},#{mouse_any_flag}}" { send-keys -M } { copy-mode -e }
```
Scroll up → copy-mode scrollback; scroll to bottom → `-e` auto-exits → type again.
A hand-rolled wheel binding that omits `alternate_on` is a REGRESSION (breaks scroll for
alt-screen apps that don't grab the mouse) — Codex caught this in a live review.

Applied in `~/.tmux.conf` (user's home, not this repo): `set -g mouse on` +
`set -g history-limit 50000`, no custom wheel binds. **User verified the live trackpad
behavior.** Residual (inherent to tmux): can't type while scrolled up — scroll to bottom or `q`.

**TODO before any tmux PR:** CAO already ships `.tmux.conf`, `tmux-install.sh`, and
`docs/tmux.md` at repo root — read them first. Our fix may already be documented; if so a
PR is unnecessary or just a docs clarification.

## Item 2 — Codex sandbox vs `--yolo` (PR candidate — RE-VERIFY first)

**Concern:** CAO runs Codex in a mode that bypasses sandboxing → a "read-only reviewer"
is not hard-enforced (CAO docs call its tool restrictions a soft system prompt).

**Mechanism:** Codex CLI has SEPARABLE native flags:
- `-s/--sandbox {read-only | workspace-write | danger-full-access}` — kernel-enforced
  (macOS Seatbelt).
- `-a/--ask-for-approval {untrusted | on-failure | on-request | never}`.
`--yolo` = `--dangerously-bypass-approvals-and-sandbox` = drops BOTH. CAO reached for it
only to avoid interactive approval stalls — but `--sandbox read-only --ask-for-approval
never` gives non-interactive AND hard-sandboxed.

**Proposed fix:** per-profile sandbox — reviewer/architect/security → `--sandbox read-only`,
developer → `--sandbox workspace-write`, all with `--ask-for-approval never`. Prefer this
over a "block destructive commands" hook (a hook is a leaky denylist; sandbox is a
capability allowlist).

**⚠️ RE-VERIFY against current source before proposing.** We first read a STALE installed
pip pkg (hardcoded `--yolo`). In v2.2.0 source `providers/codex.py` it's already
conditional:
```python
yolo = bool(self._allowed_tools and "*" in self._allowed_tools)   # ~:143
...
if profile and profile.codexProfile and not yolo:                 # ~:152
command_parts = ["codex", "--yolo"]                               # ~:155
```
So upstream partly did this. Read `providers/codex.py`, `docs/tool-restrictions.md`,
`docs/codex-cli.md`, and `test/providers/test_codex_provider_unit.py` to find the EXACT
remaining gap before writing anything.

**⚠️ Channel:** if framed as "agents can do destructive things" this is a SECURITY issue →
report via AWS private vuln-reporting page (aws.amazon.com/security/vulnerability-reporting),
**NOT** a public GitHub issue. If framed as "harden the sandbox option" (documented
behavior) → normal enhancement issue + PR. Decide framing before filing.

## Other friction (from the live eval, lower priority)

3. **Truecolor:** Terminal.app has no 24-bit color → Codex looks washed out. Use iTerm2/
   WezTerm/kitty. (iTerm2 attach: `tmux attach -t <session> -d`.)
4. **Headless 2-step:** `cao launch --headless` then a separate `open -a Terminal` +
   `tmux attach` to see a window. User wants agents to auto-open as iTerm2/Warp TABS.
   Reusable pattern: the AppleScript tab open/close in the `codex` repo's `lib/iterm.py`.
5. **Cosmetic:** launch prints "relaunch with --auto-approve" even when `--auto-approve`
   was already passed. (Good safe first-PR candidate to learn the contribution flow.)

## Review-panel idea (later)

Multi-agent blind review: architect + security + reviewer, supervisor synthesizes EVIDENCE
(not majority vote). Only worth it for risky changes (arch/security/protocol/auth/
concurrency/IPC). One strong reviewer + tests for ordinary code. GOTCHA: CAO skills are
globally visible to all agents, not per-profile scoped — check `docs/skills.md` before
"giving Codex a security skill".

## Contribution rules (from CONTRIBUTING.md)

1. Open an ISSUE first for significant work.
2. Branch off latest `upstream/main` (not a pinned tag): `git checkout -b fix/x upstream/main`.
3. Narrow, focused diff — no drive-by reformatting.
4. Tests pass + black + isort + mypy green (CI enforces; also a Trivy security scan).
5. Push to `origin` (fork) → `gh pr create --repo awslabs/cli-agent-orchestrator`.
6. First PR triggers a CLA/licensing confirmation. Watch CI, stay in the thread.
7. Security issues → private vuln-reporting page, never a public issue.

## Suggested order

1. `uv sync` → run baseline tests green (confirm dev env).
2. Read `docs/` (tmux, codex-cli, tool-restrictions, skills, flows) + `providers/codex.py`.
3. Pick a tiny safe first PR (item 5 cosmetic, or a docs fix) to learn the flow + CLA + CI.
4. Then tackle the sandbox/yolo gap (after re-verify + framing decision).

## Pipeline design — "Kai-driven" multi-model dev loop (2026-06-03, brainstorm sketch)

Goal: run our own dev workflow ON TOP OF CAO primitives (handoff/assign/send_message).
Mirrors the superpowers skill chain, but distributed across CAO agents/harnesses with
multi-model advisors. **The wheel stays with us (Andrew + Kai)** — other models advise,
they do NOT vote or co-decide. This is what keeps it from degenerating into a "panel"
where responsibility is smeared and the output averages to mush.

### The loop

```
1. CONTEXT  advisors (gemini, codex) gather task context FOR THEIR OWN ANSWERS [read-only]
            ↕ in parallel: Andrew + Kai talk
2. SPEC     Kai writes spec.md · advisors advise · WE decide what to accept
3. PLAN     plan.md written  (Kai for now — see open question)
4. BUILD    developer (claude_code + native subagents) ← plan.md → code
5. REVIEW   gemini + codex review → Kai synthesizes BY EVIDENCE (not vote)
6. E2E      e2e agent runs the test suite
```

### Roles (4)

| Role | Tools | Job |
|---|---|---|
| **kai** | supervisor set + `fs_write` | wheel + brain: brainstorm, write spec.md/plan.md, synthesize |
| **advisors** (gemini, codex) | read-only (+ sandbox) | gather context→advice in SPEC; review in step 5 |
| **developer** | code rights (`fs_*`, `execute_bash`) | claude_code + native subagents, implements plan.md |
| **e2e** | `execute_bash` | runs e2e tests after review |

Maps to superpowers: SPEC=brainstorming, PLAN=writing-plans, BUILD=executing-plans/
subagent-driven-development, REVIEW=requesting-code-review, E2E=verification-before-completion.

### Decisions locked this session

- **Scope cut (YAGNI):** all primary work on claude; gemini + codex are advisors/reviewers
  only. Dropped the symmetric "multi-model brainstorm where models question the user
  directly" — Kai fronts a single channel to Andrew.
- **Authority:** advisors advise, Andrew+Kai decide. Disagreement = one more argument on
  the table, not a vote. Synthesis BY EVIDENCE, even with only two reviewers (no ties).
- **Context stays with advisors.** They gather context as fuel for their own advice; the
  ADVICE comes back, not the raw context. No shared `context.md` seam needed.
- **File artifacts are the inter-phase seams.** spec.md / plan.md are durable, full-fidelity
  handoffs between phases (chat handoff squeezes context to lossy text). This is the
  concrete reason **kai needs `fs_write`** — load-bearing, not a nicety. Closes the
  supervisor-can't-write-spec gap from the role discussion.
- **kai = planner for now.** Concentrating spec+plan+synthesis in one context avoids
  handoff loss and keeps clear authority. Revisit if it overloads (see open question).

### Open questions (decide on the spot when we build)

- **Delegate plan-writing?** Plan-writing is arguably its OWN task, separable from spec.
  Maybe a dedicated planner agent, and maybe the **plan itself should be reviewed
  separately** (advisors review plan.md before BUILD, same as code review in step 5). A
  bad plan is more expensive than a bad diff — reviewing the plan before execution may be
  the highest-leverage checkpoint. Default for now: Kai plans, no separate plan review.
  Watch for: Kai overloaded (spec+plan+synth), or plans that miss things a fresh reviewer
  would catch.
- **Advisors sync vs async.** handoff (Kai waits for both, cleaner dialogue, slower) vs
  assign (advice drips into inbox, faster, arrives out of order). Decide per phase.
- **Read-only enforcement for advisors/reviewers is HARD-required**, not trust-based —
  ties directly to Item 2 (sandbox vs --yolo). A "reviewer" that can write is not a
  reviewer. Resolve Item 2 before relying on this loop for real work.
