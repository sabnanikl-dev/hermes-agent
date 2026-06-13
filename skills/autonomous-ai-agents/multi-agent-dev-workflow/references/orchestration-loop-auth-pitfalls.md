# Orchestration Loop Auth Pitfalls

Session-derived reference for validating a Hermes → Claude Code → CodexReviewer loop where the point of the test is that the external agents, not Hermes, perform their own handoffs.

## Claude Code `--bare` false login failure

Claude Code v2.1.x `--bare` skips OAuth/keychain reads. It may print:

```text
Not logged in · Please run /login
```

even when normal Claude Code is logged in and works.

Use non-bare builder/fix commands for OAuth/keychain-backed local Claude Code:

```bash
claude --print --dangerously-skip-permissions \
  --system-prompt-file AGENTS.md \
  "..."
```

Only use `--bare` when intentionally supplying `ANTHROPIC_API_KEY` or an `apiKeyHelper` via settings.

Smoke test before a loop run:

```bash
claude --print 'Reply exactly CLAUDE_READY'
claude --print --dangerously-skip-permissions --system-prompt-file AGENTS.md \
  'Smoke test only. Do not edit files. Run git status --short --branch, then reply DONE: CLAUDE_BUILDER_READY'
```

## CodexReviewer reviewer-token validation

Inject the reviewer GitHub PAT as a per-process `GH_TOKEN` from macOS Keychain:

```bash
TOKEN="$(security find-generic-password -a codex-reviewer -s hermes-codex-reviewer-github-token -w)"
GH_TOKEN="$TOKEN" gh api user --jq .login
GH_TOKEN="$TOKEN" codex exec --sandbox workspace-write '...review prompt...'
```

Inside Codex CLI sandbox, `gh auth status` can report `GH_TOKEN` invalid even when concrete API calls work. Prefer these concrete checks:

```bash
gh api user --jq .login
gh pr view <PR> --repo <owner>/<repo> --json reviewDecision,latestReviews --jq .
```

If `gh api user` returns the reviewer login but `gh pr review` fails, treat it as a reviewer-submit failure to debug, not as a clean loop pass.

## Dogfood-loop validity rule

For a loop-validation test, the external role must perform its own handoff:

- Builder agent creates/commits/pushes/opens the PR.
- Reviewer agent submits the GitHub review itself.

Hermes may verify, synthesize, and clean up, but if Hermes performs a handoff after the agent fails, the run is a fallback/manual recovery and must be reported as a failed loop test, even if the final GitHub state looks correct.

## Reporting pattern

When a run fails as a loop test, say so directly:

```text
This is not a clean loop pass.
Builder handoff: failed because ...
Reviewer handoff: failed because ...
Manual/Hermes fallback performed: yes/no
Verified final state: ...
Next corrected test: ...
```
