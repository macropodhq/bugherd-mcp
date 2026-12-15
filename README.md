# Official BugHerd MCP

Connect [BugHerd](https://bugherd.com) to your AI coding assistant via MCP (Model Context Protocol) so you can work with projects and tasks directly from your AI tool.

This repo is maintained by the [BugHerd](https://bugherd.com) core team and is updated with the latest links and guides for using the BugHerd MCP.

## What is BugHerd MCP?

[BugHerd MCP](https://bugherd.com) is a remote MCP server that gives AI assistants secure access to BugHerd project and task workflows.

Once connected, you can use your AI tool to help with common operations like:

- Listing projects and tasks
- Creating and updating tasks
- Adding comments
- Managing assignees, tags, and attachments
- Creating and updating project details
- Assigning a developer agent to a task, or mentioning one in a comment, so it starts work
- Connecting GitHub Copilot or Claude as a developer agent

To find out more, read the [Getting Started Guide](https://support.bugherd.com/en/articles/14835206-getting-started-with-the-bugherd-mcp-server), or check the **Install Guides** below.

## Quick Start

1. Choose your AI tool from the list below.
2. Follow the BugHerd install guide for that tool.
3. Authenticate with your BugHerd account and authorize access.
4. Start using BugHerd MCP tools from your AI workflow.

## Supported AI Tools + Install Guides

Use the guide for your preferred client:

- [Claude Code](https://support.bugherd.com/en/articles/14835255-bugherd-and-claude-code-integration)
- [Claude AI](https://support.bugherd.com/en/articles/14835961-bugherd-and-claude-ai-integration)
- [Cursor](https://support.bugherd.com/en/articles/14835263-bugherd-and-cursor-integration)
- [ChatGPT](https://support.bugherd.com/en/articles/14835258-bugherd-and-chatgpt-integration)
- [VS Code with GitHub Copilot](https://support.bugherd.com/en/articles/14835268-bugherd-and-vs-code-with-github-copilot-integration)
- [Codex CLI](https://support.bugherd.com/en/articles/14835262-bugherd-and-codex-cli-integration)
- [Cline CLI](https://support.bugherd.com/en/articles/14835261-bugherd-and-cline-cli-integration)
- [Gemini CLI](https://support.bugherd.com/en/articles/14835265-bugherd-and-gemini-cli-integration)
- [Google Antigravity](https://support.bugherd.com/en/articles/15092969-bugherd-and-google-antigravity-integration)
- [Onyx AI](https://support.bugherd.com/en/articles/15027488-bugherd-and-onyx-ai-integration)
- [Zed](https://support.bugherd.com/en/articles/14835274-bugherd-and-zed-integration)
- [Windsurf](https://support.bugherd.com/en/articles/14835272-bugherd-and-windsurf-integration)
- [Other AI tools](https://support.bugherd.com/en/articles/14835958-bugherd-and-other-ai-tools)

## Agent Skills

The [`skills/`](skills) folder contains [Agent Skills](https://agentskills.io) that teach your AI tool how to get the most out of the BugHerd MCP:

| Skill | Helps your agent |
|---|---|
| [`bugherd-projects`](skills/bugherd-projects/SKILL.md) | Find the right project, and understand websites, design assets, members, clients and share links |
| [`bugherd-read-tasks`](skills/bugherd-read-tasks/SKILL.md) | Understand a task: the issue, the page, the element, the screenshot and attachments |
| [`bugherd-create-tasks`](skills/bugherd-create-tasks/SKILL.md) | Create tasks, including pinned feedback with screenshots |
| [`bugherd-triage-tasks`](skills/bugherd-triage-tasks/SKILL.md) | Review and organise feedback: statuses, assignees, tags, and flagging what needs a person |
| [`bugherd-fix-tasks`](skills/bugherd-fix-tasks/SKILL.md) | Take a task through to a code fix, with you approving each step |
| [`bugherd-reporting`](skills/bugherd-reporting/SKILL.md) | Summarise activity for standups and client meetings |
| [`bugherd-setup-copilot`](skills/bugherd-setup-copilot/SKILL.md) | Connect GitHub Copilot as a developer agent. Confirm the repository and branch before saving |
| [`bugherd-setup-claude`](skills/bugherd-setup-claude/SKILL.md) | Connect Claude as a developer agent. Open the setup in Claude Code, then save the Fire URL and trigger token with `update_claude_setup`. That call creates the project's Developer role, so assigning or mentioning it starts a run |

If you installed `bugherd-basics`, `bugherd-reading-tasks`, `bugherd-creating-feedback`, `bugherd-triage` or `bugherd-fix-with-review`, replace those folders with the names in this table.

### Install the skills

Ask your AI tool:

> Install the BugHerd agent skills from https://github.com/macropodhq/bugherd-mcp. Copy each folder inside `skills/` into your skills folder, keeping the folder names and files as they are.

Or copy the folders inside `skills/` yourself:

- **Claude Code:** `~/.claude/skills/` for all projects, or `.claude/skills/` in one project.
- **Cursor:** install the BugHerd plugin, which includes the skills, or copy them to `~/.cursor/skills/`.
- **Other tools:** check your tool's documentation for where Agent Skills go.

AI tools that support the [MCP skills extension](https://modelcontextprotocol.io/seps/2640-skills-extension) load these skills straight from the BugHerd MCP server, so there's nothing to install.

### Best results with pinned feedback

These skills match MCP server 1.9.0.

When your AI tool can run code, it should pin every task and attach a screenshot, installing a headless browser if it needs one. `get_pin_script` links a ready-to-run Playwright capture script that measures, screenshots and uploads in two commands. Pinning from fetched page HTML is a last resort for tools that cannot run code at all, and those tasks have no screenshot. A file attached to a task is not the pin, and it is not the screenshot shown in the sidebar. If the site needs a login, the agent's browser should be signed in. Start a new chat if the pinning tools are missing from the tool list.

## Security & Authentication

BugHerd MCP is a remote MCP server that supports OAuth-based authorization (via DCR or CIMD authentication), so access is tied to your account and can be revoked at any time in BugHerd settings.

## Need Help?

- Browse all help docs: [support.bugherd.com](https://support.bugherd.com/)
- Contact BugHerd support via in-app chat or [support@bugherd.com](mailto:support@bugherd.com)
