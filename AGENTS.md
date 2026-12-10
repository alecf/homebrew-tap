# Agent rules

This file is the single home for rules that apply to AI coding agents working in this repository. `CLAUDE.md` only imports it.

## Code review before every pull request

Before opening any pull request, run `/code-review` in a fresh subagent (one with none of the authoring session's context):

- Spawn a subagent whose prompt tells it to invoke the `code-review` skill on the full branch diff (`git diff origin/HEAD...HEAD`, every commit, not just the latest) and to report its findings back in full.
- Fix the findings. For any finding you do not act on, list it in the PR description with the reason.
- If subagents are unavailable, say so in the PR description and run `/code-review` in the current session instead.
