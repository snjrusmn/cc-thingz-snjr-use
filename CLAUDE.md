# cc-thingz-snjr-use

Custom Claude Code plugin marketplace combining:
- **cc-thingz** (umputun): brainstorm, review, planning, release-tools, thinking-tools, workflow, skill-eval
- **superpowers** (obra): TDD, debugging, verification, git worktrees, subagent development, parallel agents

## Conventions
- Skills use `/<plugin>:<skill>` syntax (e.g., `/dev-core:tdd`)
- Each plugin is versioned independently
- Scripts use `${CLAUDE_PLUGIN_ROOT}` for path resolution
