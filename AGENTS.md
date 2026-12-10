# Agent rules

This file is the single home for rules that apply to AI coding agents working in this repository. `CLAUDE.md` only imports it.

## Code review before every pull request

Before opening any pull request, run `/code-review` in a fresh subagent (one that has none of the authoring session's context) against the branch's diff. Address the findings, or note in the PR description why a finding was not acted on, before opening the PR.
