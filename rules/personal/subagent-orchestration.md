---
type: rule
---

# Subagents

Driving a plan increment by increment: in a terminal use `ralph.sh`; when no terminal is available (mobile, remote, cloud), one subagent per increment, following the `agent-ralph-loop` skill's `references/chat-orchestration.md` (in the plugin cache: `~/.claude/plugins/cache/*/agent-loop/<newest>/skills/agent-ralph-loop/references/`).

A subagent knows only its brief: name in it the tools of the session it should use and when (language server, IDE, framework docs, code-quality MCP), and ask its report to say which it used. When a project's pull requests are analysed by SonarQube, each ticket's review reads the PR's quality gate and open issues and fixes them with the review's findings.
