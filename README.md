# github-project-bootstrapper

An interactive AI agent that sets up a complete GitHub project from scratch — labels, milestones, issues, and a project board — based on a natural language description of your project.

Powered by Claude Code and the `gh` CLI.

## How it works

1. Open this folder in Claude Code
2. Say: `run the bootstrapper`
3. The agent asks you about your project
4. It proposes a full setup (repo name, labels, milestones, issues)
5. You approve or request changes
6. It creates everything on GitHub automatically

## Requirements

- [Claude Code](https://claude.ai/code) installed and authenticated
- [GitHub CLI](https://cli.github.com/) installed and authenticated (`gh auth login`)

## Usage

```bash
git clone https://github.com/YOUR_USERNAME/github-project-bootstrapper
cd github-project-bootstrapper
claude
```

Then just type: `run the bootstrapper`

## What gets created

| Resource | Details |
|---|---|
| Repository | With description, visibility, and topic tags |
| Labels | Project-specific, with colors and descriptions |
| Milestones | Logical phases of the project |
| Issues | Actionable, with goals, task checklists, and acceptance criteria |
| Project board | GitHub Projects v2, linked to the repo, all issues added |
| README | Optional, generated and pushed automatically |

## Notes

- The agent never creates anything on GitHub until you explicitly approve the proposal
- If you don't like something, just say so — it will adjust and re-propose
- Works for any type of project: academic, portfolio, open source, work
