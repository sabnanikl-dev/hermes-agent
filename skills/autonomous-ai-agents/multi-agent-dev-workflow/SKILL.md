---
name: multi-agent-dev-workflow
description: "Multi-agent GitHub development workflow — headless CLI orchestration with cross-review, issue-based tracking, human-in-the-loop approval."
version: 2.0.0
author: Hermes Agent
---

# Multi-Agent Dev Workflow

## Umbrella Scope: Headless Multi-Agent Build and Review

This is the class-level skill for repo-centric multi-agent development: Hermes orchestration, Claude/Codex execution, headless build loops, cross-review, issue-based tracking, and human approval gates. The absorbed siblings now live as support references:

- `handling-codex-reviews`: how to process another agent's review comments, distinguish must-fix from optional feedback, and close the loop.
- `headless-build-loop`: how Hermes runs builder/reviewer agents repeatedly until quality gates pass.

Keep generic code-review checklists in `code-review`; use this skill for orchestration across agents and PR workflows.

Support reference:
- `references/godmode-dashboard-first-byoa.md` — use when designing or scaffolding QuadWork/tmux-style dashboard-first, bring-your-own-agent coding workflows where the harness is the source of truth and the PR review/fix loop runs automatically until merge-ready.
- `references/hermes-claude-codex-github-orchestration.md` — concise notes for the Hermes orchestrator + Claude Code builder + CodexReviewer reviewer pattern: hybrid manual/roll-call/webhook infrastructure, GitHub PR as coordination bus, separate reviewer identity, pointer-first blocker fix handoffs, and `.agentic/commands/` templates.
- `references/orchestration-loop-auth-pitfalls.md` — session-derived auth/validation pitfalls for loop tests: Claude Code `--bare` skips OAuth/keychain, CodexReviewer `GH_TOKEN` checks, and the rule that Hermes fallback handoffs invalidate a clean dogfood-loop pass.

## When to Use

Karan says "work on issue #42". Hermes orchestrates Claude Code (builder) and Codex (reviewer) via headless CLI or a dashboard/workbench, reports back with a go/no-go summary, and preserves Karan's final approval/merge authority.

This skill is best for **repo-centric GitHub workflows** where Claude Code builds and Codex cross-reviews PRs.

When designing or operating a QuadWork-like / tmux-like dashboard for Hermes-led builds, use the dashboard-first pattern in `references/dashboard-first-build-council.md`: Karan wants v1 to be dashboard-first, live-agent-pane oriented, and human-in-loop, with the project harness as source of truth and automatic PR review/fix loops after Claude opens a PR.

When the work is **consulting-operations or client-delivery oriented** — intake flows, client kanban, offer templates, and Codex-as-builder through Linear — use `codex-linear-consulting-operations` instead.

## Agent Roles

| Agent | Role | Primary Mode |
|-------|------|-------------|
| **Karan** | Vision + taste. Chooses/specs/delegates work, approves final output, and may merge to main himself. | Telegram or dashboard |
| **Hermes** | Head/operator. Reads issues, starts/supervises runs, synthesizes results, keeps Karan in the loop, and escalates risky/ambiguous decisions. | Hermes + dashboard pane |
| **Claude Code** | Lead builder. Implements from the issue + project harness, opens PRs, fixes blockers, and comments on PRs. | CLI subprocess / live pane |
| **Codex A** | Technical evaluator for correctness, tests, security, and regressions. | CLI subprocess / live pane |
| **Codex B** | Technical evaluator for architecture, maintainability, spec drift, and harness compliance. | CLI subprocess / live pane |

Key principle: Generation and evaluation are separate. Claude Code builds. Codex critiques. Hermes synthesizes. Karan decides.

For dashboard-first v1, each agent should be visible and directly addressable in a tmux-like pane. Karan should be able to chat/control Hermes, Claude Code, and each Codex reviewer while a run is active.

## Core Rules

1. ALL code requires cross-QA from the OTHER agent before merge
2. No self-approvals. Ever.
3. All work tracked via GitHub Issues (the task board), with Linear as parent/client tracker when applicable
4. Human gives go/no-go. Hermes may prepare/verify merge state, but Karan retains final merge authority unless he explicitly approves Hermes to merge.
5. **Self-review first** — the executing agent must review its own diff before opening the PR for cross-review.
6. **Automatic review/fix loop after PR open** — once Claude opens a PR, both Codex reviewers should automatically begin. If blockers exist, Claude automatically fixes, comments, pushes, and triggers re-review until merge-ready or a stop condition fires.
7. **Visual QA before human review** — Hermes uses browser tools to screenshot the preview server and verify key pages before reporting to Karan when frontend/UI is affected.
8. **One cycle = review + fix**. Max 2 cycles total (initial build + 2 review/fix rounds). Escalate to Karan if not resolved.
9. **Harness over prompt bloat** — the opened project harness, issue, PR, and comments are source of truth. Hermes should use short role commands and improve repo docs/harness when repeated context is needed.

## The Single Command Flow

```
Karan (Telegram): "lets work on issue #42"
↓
Hermes: fetches issue, checks acceptance criteria, drafts if missing
↓
Hermes runs Claude Code CLI (terminal pty=true) → builds → opens PR
↓
Hermes reviews code (reads diff via terminal/file tools)
↓
Hermes runs Codex CLI (terminal pty=true) → technical review
↓
[if issues found]
  Hermes runs Claude Code CLI → fixes → pushes
  ↓
  Hermes + Codex re-review
  ↓
  [loop until clean, max 2 cycles]
↓
Hermes sends Karan ONE message (via Telegram):
  "Issue #42 — Contact form. Codex found 2 things, both fixed.
   Build passes. No visual regressions. Recommendation: go."
↓
Karan: "go" → Hermes merges
```

Karan never opens: GitHub, Antigravity, terminal, or a code diff.

## Repository Knowledge Structure

Two files live at repo root. Everything else lives in `docs/`.

### AGENTS.md (slim — ~100 lines max)

General process bible. Applies to ANY project. Contents:
- Who does what (roles)
- Core rules (no self-approve, one task per PR, cross-review required)
- How to start a session (orientation sequence)
- How to commit and open a PR
- Branch naming convention
- Merge policy

AGENTS.md uses progressive disclosure — table of contents pointing to `docs/`, not a monolith.

**Important:** Hermes natively discovers AGENTS.md from the working directory and injects it into the system prompt. It also supports progressive subdirectory discovery. This means AGENTS.md is doing double duty:
1. Hermes reads it automatically as its project context
2. Claude Code reads it when you pass `--system-prompt-file AGENTS.md`

Both agents see the same rules. Write it tool-agnostic ("the implementing agent should...") rather than addressing a specific tool.

### docs/spec.md (project-specific, living document)

Project context. Contents:
- What the project is (1 paragraph)
- Tech stack + versions
- Design system reference (colors, typography, tokens)
- Current architecture overview
- Open issues / known blockers
- Links to detailed docs (design/, api/, friction/)

**Spec drift convention (Option B):** Every PR that changes architecture MUST update spec.md. A weekly cron checks if spec.md was modified in the last 7 days. If not, flag it for review.

### docs/ directory layout

```
docs/
├── spec.md                 # Living project context
├── design/                 # Brand guidelines, inspiration, screenshots
├── api/                    # API schemas, endpoints
├── friction/               # Running logs — what broke and how we fixed it
└── conventions/            # Code style, naming, golden principles
```

Rule: If knowledge lives outside the repo, it doesn't exist to the agent.

## Session Lifecycle (Headless)

Every agent session starts with explicit orientation. No auto-discovery. No hidden context.

## Execution Model

Claude Code and Codex CLIs are **synchronous** — they run to completion, print to stdout, and exit. Hermes knows they're done because the process returns. No webhooks needed for the manual MVP.

For durable orchestration infrastructure, prefer a hybrid trigger model rather than pure cron:

1. **Manual trigger first** — Karan or Hermes starts a specific GitHub issue loop explicitly. This proves prompts, worktree isolation, PR verification, reviewer identity, and fix loops before autonomy.
2. **Roll-call watchdog second** — a periodic 5–10 minute reconciliation loop reads the run ledger and live GitHub state, advances only deterministic safe transitions, and stays quiet unless actionable. It catches missed events, stale workers, absent reviews, red/stuck CI, and ready-but-unreported PRs.
3. **GitHub webhooks third** — once stable, use issue label, PR opened/synchronized, review submitted, and CI completed events as the primary wake-up path. Keep roll call as the fallback, not the brain.

Hermes/GodMode owns the run state machine and local ledger; GitHub Issues/PRs/reviews remain the task and review truth. Cron should not independently choose new work until manual and roll-call modes have proven reliable.

### Mode Selection

| Task Type | Mode | Timeout | Rationale |
|-----------|------|---------|-----------|
| Quick fixes (<20 lines) | Foreground | 300s | Fast, no overhead |
| New features, components | Background + notify | 600s | Hermes stays responsive |
| Full page builds, complex flows | Background + polling | 1800s | Progress updates for Karan |

### Foreground (default)

```bash
terminal(command="claude --print ...", timeout=300)
```

Hermes waits. When the process exits, Hermes reads stdout. Good for quick tasks.

### Background + notify

```bash
terminal(command="claude --print ...", background=true, notify_on_complete=true)
```

Hermes gets notified when the process finishes. Good for builds that take 5–15 minutes.

### Background + polling (long builds)

```bash
session = terminal(command="claude --print ...", background=true)
# Poll every 2 minutes, send Karan "still building..." updates
```

Good for complex features where Karan wants progress updates.

### Completion Markers

All prompts must include a machine-readable completion marker so Hermes can parse results without reading walls of output:

**Claude Code builds:**
```
At the very end of your output, print exactly:
DONE: PR=<number> BRANCH=<branch> STATUS=success|failure
```

**Codex reviews:**
```
At the very end of your output, print exactly:
DONE: STATUS=pass|fail BLOCKING=<count>
```

---

### 5.1 Claude Code Build Session

```bash
# Hermes runs this via terminal(command="...", pty=true)
env -u GH_TOKEN claude --print --dangerously-skip-permissions \
  --system-prompt-file AGENTS.md \
  "Read docs/spec.md for project context.
   Read issue #42 (fetch via GitHub API).
   Start with git status to orient yourself.
   Run existing tests to verify baseline before touching anything.
   Create branch feat/issue-[#].
   Implement per acceptance criteria.
   Run build and tests.
   Commit with descriptive message.
   Push and open PR.
   In the PR description, add this signature at the bottom:
   '---\nBuilt by: Claude Code via Hermes orchestration\nIssue: #42'
   At the very end of your output, print exactly:
   DONE: PR=<number> BRANCH=<branch> STATUS=success|failure"
```

Fresh session every time. No `--continue`. Context is loaded from files, not from previous session state. Do **not** use `--bare` for Claude Code builder/fix runs unless you intentionally provide `ANTHROPIC_API_KEY` or an `apiKeyHelper`; Claude Code v2.1.x `--bare` skips OAuth/keychain reads and can falsely fail with `Not logged in` even when interactive/non-bare Claude Code is logged in. When using a separate reviewer `GH_TOKEN` in the same Hermes terminal session, invoke the builder with `env -u GH_TOKEN claude ...` unless you intentionally provide a builder-specific token; the terminal environment can persist exported `GH_TOKEN` across calls, causing Claude to open PRs as the reviewer account and invalidating the identity-split loop test. Prefer prompt files or carefully single-quoted prompts for long CLI prompts so shell backticks in instructions do not execute before the agent receives them.

### 5.2 Codex Review Session

```bash
# Hermes runs this via terminal(command="...", pty=true)
codex exec --full-auto "Review PR [#].
   Check for: type issues, logic bugs, anti-patterns, security issues.
   Do NOT review design/taste — that's Hermes + Karan's job.
   Output only BLOCKING issues with file:line references.
   After listing findings, post a review comment on the PR using the GitHub API
   (or include the comment in your output for Hermes to post).
   The comment must end with this signature:
   '---\nReviewed by: Codex via Hermes orchestration\nPR: #[#] | Issue: #[#]'
   At the very end of your output, print exactly:
   DONE: STATUS=pass|fail BLOCKING=<count>"
```

**Codex CLI Flags (Verified):**
- **Primary:** `--sandbox workspace-write` for non-destructive review/edit sessions. Codex CLI v0.130.0 warns that `--full-auto` is deprecated.
- **Fallback:** older installs may still accept `--full-auto`; use only when `--sandbox workspace-write` is unavailable.
- **Avoid:** `--yolo` unless explicitly approved for a throwaway/sandboxed worktree; it bypasses all approvals.

Fresh session. Codex has no knowledge of the build process or Claude Code's reasoning.

### 5.3 Claude Code Fix Session (if needed)

```bash
env -u GH_TOKEN claude --print --dangerously-skip-permissions \
  --system-prompt-file AGENTS.md \
  "Checkout branch feat/issue-[#].
   Read docs/spec.md for context.
   Fix these issues: [Codex findings + Hermes findings].
   Run build and tests after fixes.
   Commit amend or new commit. Push.
   Post a comment on the PR summarizing what was fixed.
   The comment must end with:
   '---\nFixed by: Claude Code via Hermes orchestration\nPR: #[#] | Issue: #[#]'
   At the very end of your output, print exactly:
   DONE: PR=<number> BRANCH=<branch> STATUS=success|failure"
```

### 5.4 Loop Termination

- **One cycle = review + fix.** Max 2 cycles total (initial build + 2 review rounds = up to 3 reviews).
- If issues persist after 2 fix attempts, escalate to Karan: "This issue is hitting complexity we didn't anticipate. Needs your input."
- Hermes can short-circuit. If Hermes disagrees with a Codex finding (false positive), Hermes notes it in the summary and doesn't force a fix loop.

### 5.5 Hermes Subagent Delegation (read-only tasks)

For tasks that don't require Claude Code or Codex specifically, Hermes can use its native `delegate_task` to spawn subagents with isolated context. Best used for:

- **Parallel research**: Searching docs, checking upstream APIs, reading changelogs
- **Code analysis**: Scanning files for patterns, checking for regressions across modules
- **Summarization**: Condensing large diffs or test output before it enters the primary context

```python
# Example: Hermes delegates research while Claude Code builds
delegate_task(tasks=[
    {"goal": "Check if the Formspree API has changed since our last integration",
     "context": "We use Formspree for contact form submissions. Check their docs.",
     "toolsets": ["web"]},
    {"goal": "Scan frontend/ for any existing contact form components we should reuse",
     "context": "Project at /path/to/repo. Look for form components or patterns.",
     "toolsets": ["file"]}
])
```

Rule of thumb: `delegate_task` for reasoning-heavy read-only work. `terminal(pty=true)` for spawning Claude Code / Codex as external builder/reviewer processes.

### GitHub-as-artifact-bus fix cycles
When Claude Code is the builder and Codex/CodexReviewer leaves PR feedback, do not make Hermes the default blocker-transcript courier. Prefer a PR-feedback-first fix prompt: tell Claude Code to read the latest GitHub PR reviews, review threads, inline comments, and conversation comments itself, identify unresolved blocking feedback from the reviewer, fix only those blockers, run verification, push a follow-up commit, and comment what changed. Hermes may normalize blocker text for synthesis/audit/fallback, but live GitHub PR feedback is the source of truth. If the builder cannot access GitHub, treat that as an infrastructure blocker or explicit fallback mode.

### Separate reviewer GitHub identity
When practical, run CodexReviewer from a distinct GitHub account/token from the builder account. This enables real PR reviews/approvals or request-changes states and avoids same-account self-review limitations. CodexReviewer should usually have read + PR review/comment permissions and no content write/merge/deploy authority.

When using a macOS Keychain-stored reviewer PAT, fetch it only at process launch and inject it as per-process `GH_TOKEN` rather than exporting it globally. Smoke-test with `GH_TOKEN=*** gh api user --jq .login` before the reviewer run. Inside Codex CLI sandbox, `gh auth status` may incorrectly report `GH_TOKEN` invalid even when `gh api user` and PR reads work; trust concrete `gh api`/`gh pr view` smoke tests over `gh auth status` for that path. For loop-validation tests, the reviewer agent itself must submit the GitHub review; if Hermes submits the review body after Codex cannot, mark the run as a failed/fallback test rather than a clean loop pass. If Codex's `gh pr review` path repeatedly fails with a transient `api.github.com` transport error while `gh api` reads work, Codex may submit the review itself through `gh api -X POST repos/<owner>/<repo>/pulls/<pr>/reviews --input review.json` (`event: APPROVE` or `REQUEST_CHANGES`) and then verify the review via the reviews API. This is acceptable because the reviewer agent, not Hermes, performed the mutation.

### Hermes-owned repo-local orchestration templates
For repo-local templates used by Hermes to dogfood the loop, prefer an explicit namespace such as `.agentic/hermes-orchestration/` instead of a generic `.agentic/commands/` folder. The folder README should state that these are Hermes operational templates, not product runtime commands or feature requirements, unless a scoped GitHub Issue explicitly asks for product support.

## PR Comment Signatures

Every agent action on a PR must be signed. Since Claude Code, Codex, and Hermes all act as `sabnanikl-dev` on GitHub, signatures create a readable audit trail.

### Signature Format

All signatures follow this pattern:
```markdown
---
<Action> by: <Agent> via Hermes orchestration
PR: #<N> | Issue: #<N>
```

### Where Signatures Go

| Action | Location | Example |
|--------|----------|---------|
| **Claude Code opens a PR** | Bottom of PR description | `Built by: Claude Code via Hermes orchestration` |
| **Claude Code pushes fixes** | New comment on PR | `Fixed by: Claude Code via Hermes orchestration` |
| **Codex reviews** | Review comment on PR | `Reviewed by: Codex via Hermes orchestration` |
| **Hermes merges** | Merge comment on PR | `Merged by: Hermes on behalf of Karan` |

### Rules

- Signatures go at the **bottom** of PR descriptions or comments
- Use the exact format above — consistent, machine-parseable
- If an agent cannot post a comment directly (e.g., Codex CLI has no GitHub API access), include the comment text + signature in its output, and Hermes will post it via `gh pr comment`
- Hermes should verify signatures exist when reviewing PRs

### Hermes Posting Comments

If an agent's CLI cannot post GitHub comments directly, Hermes posts on its behalf:

```bash
# Post review comment from Codex output
gh pr comment <N> --body "$(cat codex-review-output.md)"

# Post fix summary from Claude Code output
gh pr comment <N> --body "$(cat claude-fix-output.md)"
```

---

## Review Standards

### What Codex Checks (technical)
- Type correctness (TypeScript strict mode)
- Logic bugs and edge cases
- Anti-patterns (any casts, magic numbers, tight coupling)
- Security (unsafe inputs, leaked keys, XSS vectors)
- Unused imports / dead code

### What Hermes Checks (synthesis + visual)
- Does the PR actually solve the issue?
- Are acceptance criteria met?
- Visual QA — browser screenshots of affected pages
- No console.log or debug code left in
- Code style consistency
- Cross-review synthesis — reconciling Codex findings with Hermes's own review

### What Karan Checks (taste + vision)
- Does it feel right?
- Does it match the brand?
- Is the UX what we intended?

Karan never checks: Type correctness, edge cases, whether tests pass. That's the agents' job.

## Branch Naming

- Hermes: `fe/hermes-<description>`
- Claude Code: `fe/cd-<description>`
- Codex: `fe/codex-<description>`
- GPT agent: `fe/gpt-<description>`
- Urgent fixes: `hotfix/<description>`
- Integration (temporary): `preview/<name>` — only for consolidating multiple PRs, delete after merge

## PR Requirements

- Linked to a GitHub Issue
- Summary of changes and reasoning
- No unrelated refactoring in the same PR
- All changes tested before opening

## AI Slop Prevention (Harness Engineering Patterns)

Agents accumulate suboptimal patterns over time ("AI slop"). Prevent this with:

### Golden Principles (mechanical, not suggestions)
- No hardcoded hex colors — must use femme-* Tailwind tokens
- No `console.log` or debug code in production
- No unused imports in committed code
- No arbitrary Tailwind values `[]` — extend config instead
- Components follow existing naming conventions
- No placeholder implementations — full implementations only
- Parse, don't validate — type safety at boundaries
- **Search before implementing** — use `rg` / `grep` to check if similar code already exists

### Enforcement Layers
1. **Pre-write** — AGENTS.md + docs/ progressive disclosure teach conventions
2. **Pre-commit** — ESLint/Stylelint catch violations locally
3. **Pre-review** — executing agent self-reviews its own diff
4. **Cross-review** — other agent reviews the PR diff
5. **Visual QA** — Hermes screenshots key pages, catches visual regressions

## Communication Protocol

| Channel           | Purpose                                                       |
| ----------------- | ------------------------------------------------------------- |
| **Telegram**      | Human ↔ Hermes only. Issue creation, go/no-go, questions.     |
| **GitHub Issues** | Task tracking. Single source of truth for what's in progress. |
| **GitHub PRs**    | Code review between agents. Human sometimes may read these.   |
| **AGENTS.md**     | Process rules. All agents must read.                          |
| **docs/spec.md**  | Project state. Updated by agents as work progresses.          |

No Slack, no Notion, no Google Docs. If it's not in the repo or Telegram, it doesn't exist.

### PR as the Agent Coordination Bus

For GitHub-first coding workflows, treat the PR itself as the shared coordination layer between builder and reviewer agents:

- Prefer a separate GitHub identity for the reviewer agent (for example `CodexReviewer`) so reviews can be real GitHub `APPROVE` / `REQUEST_CHANGES` events instead of same-account synthetic comments.
- When review blockers exist, do **not** normally paste Hermes' summarized blocker text into the builder prompt. Prompt the builder to read the live PR reviews, review threads, inline comments, and conversation comments itself, then fix only unresolved blocking feedback.
- Hermes may include only a compact fallback blocker capsule when the builder cannot access GitHub directly; label it as fallback data and still point back to the live PR as source of truth.
- Hermes remains the adjudicator: classify reviewer findings as blocking, follow-up, false positive, or needs-human before advancing the run state, but keep durable coordination on GitHub rather than in private chat transcripts.

## Error Handling & Escalation

| Scenario | Action |
|----------|--------|
| Build fails after fix | Loop again (count toward max 2 cycles) |
| Codex and Hermes disagree | Hermes decides, notes it in summary |
| Issue ACs are unclear | Hermes drafts ACs, asks Karan to confirm |
| Max 2 review cycles exceeded | Escalate to Karan with context |
| Merge conflict on PR | **Auto-resolve trivial conflicts** (lockfiles, generated code). **For semantic conflicts**, escalate to Karan with a summary of what each branch changed and a recommended action. |
| Visual regression detected | Block merge, ask Claude Code to fix |
| Agent hangs or crashes | Kill process, restart fresh session |
| Claude Code or Codex CLI unavailable | Hermes reports to Karan, suggests manual fallback |
| Terminal backend timeout | Retry once with increased timeout, then escalate |

## Merge Conflict Resolution Policy

**Trivial conflicts (auto-resolve by Hermes):**
- Lockfiles (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`) — accept both and regenerate
- Generated code (build artifacts, `.d.ts` files, auto-generated API clients)
- Snapshot files (Jest, Playwright) — accept both and regenerate
- Import order conflicts in `src/App.tsx` where both sides added different imports — keep all

**Semantic conflicts (escalate to Karan):**
- Both branches modified the same business logic
- Both branches added different implementations of the same feature
- Component API changed in conflicting ways
- Database schema conflicts

When escalating, provide:
1. Branch names and PR numbers
2. Files with conflicts
3. Summary of what each branch changed in those files
4. Recommended action (which branch's approach is better, or whether to combine)

## CRITICAL: Post-Merge Verification (Mandatory)

After ANY merge API call (`PUT /repos/{owner}/{repo}/pulls/{n}/merge`):

1. **Parse the response body** — check for `"merged": true` in the JSON response
2. **If response is ambiguous or missing**, re-query: `GET /repos/{owner}/{repo}/pulls/{n}` and confirm `"merged": true` and `"state": "closed"`
3. **Verify the commit landed on main**: `GET /repos/{owner}/{repo}/branches/main` — the latest commit message should match
4. **NEVER report "merged" to the human without completing steps 1-3**
5. If merge fails (conflicts, branch protection, etc.), report the actual error state immediately — do not retry silently or claim success

This rule exists because a false "merged" report left the Femme Events repo in a broken state for 12+ hours. Trust erosion from false confirmations is the most damaging kind of agent error.

## CRITICAL: Post-Push Verification (Mandatory)

After `git push` to a PR branch, ALWAYS verify the commit landed on GitHub:

1. Run `gh pr view <N> --json commits --jq '.commits[] | .oid[:7] + " " + .messageHeadline'`
2. Confirm your new commit appears in the output
3. If it doesn't appear, the push may have failed silently or you may have pushed the wrong branch

Alternative: wrap verification in `execute_code` with structured error handling:

```python
import subprocess, json, sys

def verify_push(pr_number, expected_commit_msg_substring):
    try:
        result = subprocess.run(
            ['gh', 'pr', 'view', str(pr_number), '--json', 'commits'],
            capture_output=True, text=True, check=True
        )
        data = json.loads(result.stdout)
        commits = data.get('commits', [])
        for c in commits:
            if expected_commit_msg_substring in c.get('messageHeadline', ''):
                return {"verified": True, "commit_oid": c.get('oid', '')[:7]}
        return {"verified": False, "error": f"Commit '{expected_commit_msg_substring}' not found in PR #{pr_number}", "commits": [c.get('messageHeadline') for c in commits]}
    except subprocess.CalledProcessError as e:
        return {"verified": False, "error": f"gh CLI failed: {e.stderr.strip()}", "commits": []}
    except json.JSONDecodeError as e:
        return {"verified": False, "error": f"Invalid JSON from gh: {e}", "commits": []}
    except Exception as e:
        return {"verified": False, "error": f"Unexpected error: {str(e)}", "commits": []}

result = verify_push(42, "fix: address review")
print(json.dumps(result, indent=2))
```

This rule exists because a bug-fix commit was reported as "pushed" but only existed locally. The commit was lost when switching branches, and the buggy code was still on the PR.

## Verification via execute_code (Token Optimization)

For mechanical verification steps, use `execute_code` to collapse multiple tool calls into a single inference turn:

```python
import subprocess, json, sys

def verify_merge(pr_number):
    try:
        result = subprocess.run(
            ['gh', 'pr', 'view', str(pr_number), '--json', 'merged,state'],
            capture_output=True, text=True, check=True
        )
        data = json.loads(result.stdout)
        assert data.get('merged') == True, f"PR not merged: merged={data.get('merged')}"
        assert data.get('state') == 'CLOSED', f"PR not closed: state={data.get('state')}"
        return {"ok": True, "pr": pr_number, "state": data.get('state')}
    except AssertionError as e:
        return {"ok": False, "pr": pr_number, "error": str(e)}
    except subprocess.CalledProcessError as e:
        return {"ok": False, "pr": pr_number, "error": f"gh CLI failed: {e.stderr.strip()}"}
    except Exception as e:
        return {"ok": False, "pr": pr_number, "error": f"Unexpected: {str(e)}"}

print(json.dumps(verify_merge(42), indent=2))
```

## Integration Branch "Ship PR" Pattern

When Claude Code's follow-up fixes land on an integration branch (e.g., `preview/all-issues`) that contains all the latest work:

1. Check if the integration branch is missing code from any individual PR branch
2. If missing, merge the individual branch INTO the integration branch locally: `git merge origin/fe/cd-blog-infrastructure`, resolve conflicts
3. Push the updated integration branch to origin
4. Create ONE PR from the integration branch → main. In the body, list all issues it closes and note that it supersedes the individual PRs
5. Immediately close all the individual PRs as superseded after the ship PR merges
6. Delete all stale branches

This is cleaner than backporting fixes into individual PR branches and avoids merge-conflict chaos at merge time.

## Resolving Merge Conflicts on Integration PRs

When an integration PR (e.g., `preview/all-issues` → `main`) has conflicts because `main` moved forward after the PR was opened:

1. Clone the repo fresh to a temp directory
2. `git checkout <integration-branch>`
3. `git rebase main` — replay integration commits on top of current main
4. Resolve conflicts at each step (commonly `src/App.tsx` imports, `package.json` deps, `CLAUDE.md`)
   - For App.tsx: usually both sides added different imports/components — keep all of them
   - For package.json: usually both sides added different deps — keep all, validate JSON
   - For package-lock.json: merge both sides, or accept incoming and regenerate
5. `git push origin <branch> --force-with-lease`
6. Wait ~5 seconds, then re-check PR mergeable state via API
7. Only merge once `"mergeable": true` and `"mergeable_state": "clean"`
8. Follow Post-Merge Verification steps above

## Context Management

Context windows are the constraint. Structured files are the solution.

**Tactics:**
- Fresh sessions per task — no `--continue`, no compaction
- Explicit file loading — agent is told exactly what to read
- JSON for machine state — task tracking, progress (resilient to LLM corruption vs. Markdown)
- Progressive disclosure — don't dump the entire spec into context
- Subagent delegation for read-only tasks — keeps primary context clean
- Strip scaffolding as models improve — every harness component encodes an assumption about what the model can't do

## Friction Log → Skill Self-Improvement Loop

When Hermes hits a problem during the workflow:

1. **Document it** in `docs/friction/YYYY-MM-DD-<slug>.md` (what happened, what fixed it)
2. **Update the skill** via `skill_manage(action="patch")` if the fix changes the procedure
3. **Update AGENTS.md** if the fix is a new convention all agents need to follow

Example: Hermes discovers that Codex `--yolo` flag was deprecated in favor of `--auto-approve`.
- Friction log: "Codex --yolo failed. Used --auto-approve instead."
- Skill patch: Update `references/review-prompt.md` with new flag
- AGENTS.md: No change needed (it's tool-specific, not a convention)

## Pitfalls — Antigravity/Claude Code Specific

- **Do not disturb another agent's active worktree** — if Claude Code/Antigravity is actively working in the main checkout (e.g., `git status` shows modified files on `fe/cd-*`), do NOT switch branches, reset, stash, or edit files in that checkout. Instead create an isolated worktree from latest main:
  ```bash
  mkdir -p ~/projects/femme-events/worktrees
  git fetch origin main --prune
  git worktree add ~/projects/femme-events/worktrees/<task-slug> origin/main -b fe/hermes-<task-slug>
  ```
  Work, test, commit, push, and open the PR from the isolated worktree. Before reporting, verify the original checkout is still on the other agent's branch and clean except for that agent's expected files. This avoids clobbering Claude's local progress while Hermes handles unrelated issues in parallel.
- **Claude Code may leave changes uncommitted/unpushed** — during an Antigravity session, Claude Code can make local file changes that never get pushed to GitHub or opened as PRs. If the human says "I changed X but don't see it", check:
  1. `git status` on the local repo for uncommitted changes
  2. `git branch -a` for branches that exist on the Mac but not on GitHub
  3. `git stash list` for stashed work
  - Solution: Tell Claude Code in Antigravity to "commit everything, push to a new branch, and open a PR"
- **Claude Code uses preview/all-branches integration branches** — Claude Code often pushes follow-up fixes (font tweaks, sizing adjustments, text changes, palette updates) to a single integration branch like `preview/all-issues` instead of updating individual feature branches. If the human says "I worked on X today but don't see it in the PRs", check for `preview/*` branches on the repo. They contain the fully-integrated working state.
- **Don't backport fixes to individual PR branches** — when preview/all-issues (or similar integration branch) exists with all follow-up fixes across multiple features, DON'T ask Claude to backport changes into individual PR branches. Merge the integration branch as a single PR to main instead. It supersedes the individual PRs and is the cleanest path.
- **Antigravity MCP is not .env file access** — Claude Code in Antigravity should use its MCP-configured GitHub auth, NOT scrape local env files. That's a security boundary violation.
- **PR review via API blocked for same-account PATs** — if your classic PAT is under `sabnanikl-dev` and Claude Code pushes under the same account, you CANNOT approve PRs through the GitHub API (422: "Review Can not approve your own pull request"). Hermes must do manual review analysis and report to Karan for the go/no-go decision.

## Pitfalls

- **Do NOT push work to main** — only merge PRs after cross-QA + human approval
- **Do NOT create code without an Issue** — every PR must trace back to a task
- **Hermes should never self-approve** — always wait for Claude Code review
- **Do NOT include multiple unrelated changes in one PR** — one task, one PR
- **Check integration branches** — Claude Code may push an integration branch (like `preview/all-issues`) that contains all fixes but might miss some features from individual PRs. When reviewing, check both: individual PRs AND any integration branches. The integration branch is the ground truth for what Karan actually saw.
- **Claude Code should NEVER read files outside the repo** (like local env files). If it does, that's a security violation. GitHub auth should work via MCP server.
- **PAT limitations** — A GitHub PAT with `repo` scope cannot approve PRs from the same account. PR reviews fail with "Review Can not approve your own pull request." Claude Code and Hermes both act as `sabnanikl-dev`, so automated approvals won't work.
- **Review before merging** — Claude's PRs don't capture all changes Karan saw locally. Follow-up fixes (font glyphs, sizing tweaks, CTA changes, palette updates) often live on separate integration branches. Always check for those before reviewing.
- **Fine-grained PATs cannot create PRs** — they can create/delete issues but PR creation returns 403 "Resource not accessible". Use a classic PAT with `repo` scope.
- **Branch protection on personal repos requires GraphQL** — the REST `PUT /branches/main/protection` API always fails for personal (non-org) repos due to org-only `restrictions` parameter. Use the GraphQL `createBranchProtectionRule` mutation with `repositoryId`.
- **Claude Code is not a real GitHub user** — cannot assign Issues to it directly, use `assigned:claude-code` label instead
- **PR conflicts from stale base branches** — if a PR was created before a file existed on main (e.g., PR adds CLAUDE.md to a repo that already has CLAUDE.md from a prior merge), it will show "dirty" mergeable_state. Fix by:
  1. Close the stale PR
  2. Create a new branch from `main`, apply just the new changes
  3. Open a fresh PR
- **Nested repo paths with spaces** — user's repo lives at `~/projects/femme-events/website/Femme Events Website Build/Femme-Events-Website/`. The outer folder sometimes has a stray `.git` folder from a prior init that tracks everything (bloated). Fix: delete the outer `.git` (`rm -rf "Femme Events Website Build/.git"`). Git should only live inside the inner `Femme-Events-Website/` directory.
- **End-Session Protocol** — `.claude/skills/end-session-audit.md` exists in the repo as a mandatory checklist all lead dev agents must run before signing off. It catches orphaned branches, unlinked commits, and unpushed changes. Hermes should verify it was run when reviewing PRs.
- **Contaminated branch fix: cherry-pick onto clean branch** — When another agent's feature branch includes your commits from a different PR (because they branched from your un-merged branch), their PR becomes contaminated with unrelated + potentially buggy code. Do NOT merge the contaminated PR. Instead: (1) close the contaminated PR with an explanation, (2) cherry-pick only the relevant commit(s) onto a fresh branch from current main, (3) open a clean PR with just the intended changes.
