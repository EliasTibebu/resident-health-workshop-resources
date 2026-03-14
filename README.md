# Redirect Health Agentic Engineering Workshop

**AI-Assisted Development for Redirect Health**

Most developers using AI coding tools are stuck in a frustrating loop: impressive demos that fall apart in real projects, inconsistent results between sessions, and hours lost cleaning up AI-generated code. The difference between developers who struggle and those who thrive isn't the AI - it's the system around it.

This workshop teaches you how to build that system. You'll create an "AI Layer" in your codebase: persistent rules, on-demand context, and reusable workflows that turn AI from an unpredictable chat tool into a reliable development partner.

## What You'll Learn

| Module | Topic |
|--------|-------|
| 01 | **The New SDLC** - How AI transforms the development lifecycle from PRD to deployment |
| 02 | **Setting the Stage** - PRDs, scoping work, and connecting to Jira |
| 03 | **The PIV Loop** - Plan, Implement, Validate methodology |
| 04 | **Foundations** - Building your AI layer (Global Rules, Commands, Skills) |
| 05 | **AI in CI/CD** - Automated code review, security scanning, and deployment |
| 06 | **AI-Native Architecture** - Optimizing codebases for agents (VSA, Priming, Component Sizing) |

## Hands-On Exercises

1. **Baseline** - Apply your current AI workflow to a brownfield development task
2. **PIV Loop** - Apply planning, implementing, and validating to the same task
3. **Build a Skill** - Create your own workflow skill to automate something you do daily/weekly
4. **AI-Optimized** - Build on top of an AI-optimized codebase (Next.js)

## Contents

### Presentation

- [`resident-health-workshop-slides.pptx`](./resident-health-workshop-slides.pptx) - Main workshop presentation

### Diagrams

| File | Description |
|------|-------------|
| [`Excal-1-Workshop-Guide.png`](./diagrams/Excal-1-Workshop-Guide.png) | Workshop structure overview |
| [`Excal-2-SystemGap.png`](./diagrams/Excal-2-SystemGap.png) | The system gap problem |
| [`Excal-3-PIVLoop.png`](./diagrams/Excal-3-PIVLoop.png) | Plan, Implement, Validate loop |
| [`Excal-4-GlobalRules.png`](./diagrams/Excal-4-GlobalRules.png) | Global rules structure |
| [`Excal-5-ReusablePrompts.png`](./diagrams/Excal-5-ReusablePrompts.png) | Reusable prompts pattern |
| [`Excal-6-AI-Optimized-Codebases.png`](./diagrams/Excal-6-AI-Optimized-Codebases.png) | AI-optimized codebase structure |

### Claude Code Configuration

Example configuration demonstrating the AI Layer concepts from the workshop.

#### Global Rules Template

- [`.claude/CLAUDE-template.md`](./.claude/CLAUDE-template.md) - Template for creating project-specific global rules

#### Commands

| Command | Description |
|---------|-------------|
| [`/prd-interactive`](./.claude/commands/prd-interactive.md) | Create a Product Requirements Document (interactive, asks questions) |
| [`/create-prd`](./.claude/commands/create-prd.md) | Generate a comprehensive PRD from conversation context |
| [`/plan`](./.claude/commands/plan.md) | Generate an implementation plan |
| [`/implement`](./.claude/commands/implement.md) | Execute a plan with validation loops |
| [`/validate`](./.claude/commands/validate.md) | Run linter, type checker, and tests |
| [`/review`](./.claude/commands/review.md) | Code review workflow |
| [`/create-rules`](./.claude/commands/create-rules.md) | Generate CLAUDE.md from codebase analysis |
| [`/create-stories`](./.claude/commands/create-stories.md) | Generate Jira user stories from a PRD |
| [`/security-review`](./.claude/commands/security-review.md) | Security review of code changes |
| [`/prime`](./.claude/commands/prime.md) | Load full project context |
| [`/prime-client`](./.claude/commands/prime-client.md) | Load frontend context |
| [`/prime-server`](./.claude/commands/prime-server.md) | Load backend context |
| [`/prime-components`](./.claude/commands/prime-components.md) | Learn component patterns |
| [`/prime-endpoint`](./.claude/commands/prime-endpoint.md) | Learn end-to-end endpoint patterns |
| [`/install`](./.claude/commands/install.md) | Install project dependencies |

#### Skills

| Skill | Description |
|-------|-------------|
| [`agent-browser`](./.claude/skills/agent-browser/SKILL.md) | Browser automation for web testing and validation |
| [`pptx-generator`](./.claude/skills/pptx-generator/SKILL.md) | Generate and edit presentation slides, LinkedIn carousels, and manage reusable layouts |

##### Installing agent-browser

The `agent-browser` skill requires the [Vercel agent-browser CLI](https://github.com/vercel-labs/agent-browser) to be installed:

```bash
# Install globally via npm
npm install -g agent-browser

# Download the browser (Chromium)
agent-browser install
```

**Linux users** need additional system dependencies:

```bash
agent-browser install --with-deps
```

**Verify installation:**

```bash
agent-browser --help
```

**Version pinning tip:** If using npx, keep install and run on the same version:

```bash
npx agent-browser@latest install
npx agent-browser@latest open example.com
```

### MCP Servers

This repo includes a [`.claude/.mcp.json`](./.claude/.mcp.json) configuration for the [official Atlassian Rovo MCP server](https://github.com/atlassian/atlassian-mcp-server). When configured, commands like `/create-stories` can push stories directly to Jira.

**Setup:**
1. Requires Node.js v18+ and an Atlassian Cloud account
2. On first use, a browser window opens for OAuth authentication
3. Supports Jira, Confluence, and Compass

**Or add via CLI:** `claude mcp add --transport sse atlassian https://mcp.atlassian.com/v1/mcp`

### GitHub Actions (CI/CD)

Example workflows in [`.github/workflows/`](./.github/workflows/) demonstrating AI in CI/CD:

| Workflow | Trigger | Description |
|----------|---------|-------------|
| [`claude.yml`](./.github/workflows/claude.yml) | `@claude` in PR/issue comments | Interactive Claude Code assistant on GitHub |
| [`pr-review.yml`](./.github/workflows/pr-review.yml) | PR opened/updated | Automated code review with Claude Code |
| [`security-review.yml`](./.github/workflows/security-review.yml) | PR opened | Security vulnerability scanning |

#### Getting the GitHub Actions Working

1. **Install the Claude GitHub App** on your repository:
   - Go to [github.com/apps/claude](https://github.com/apps/claude)
   - Click "Install" and select the repository
   - The app needs read/write access to Contents, Issues, and Pull Requests

2. **Add your API key as a repository secret:**
   - Go to your repo's **Settings > Secrets and variables > Actions**
   - Click **New repository secret**
   - Name: `ANTHROPIC_API_KEY`
   - Value: Your API key from [console.anthropic.com](https://console.anthropic.com)

3. **Test it:**
   - Create a new issue or PR and mention `@claude` in a comment
   - Claude will respond within the thread
   - For automatic PR reviews, just open a PR and the `pr-review.yml` workflow triggers automatically

4. **Optional - use your Claude subscription instead of API key:**
   - Run `claude setup-token` locally to generate an OAuth token
   - Add it as a secret named `CLAUDE_CODE_OAUTH_TOKEN`
   - In `claude.yml`, swap the `anthropic_api_key` line to use the OAuth token
   - Note: OAuth tokens expire in ~24 hours and need periodic refresh

#### Quick setup via CLI

If you have Claude Code installed, you can run `/install-github-app` inside Claude Code to set everything up interactively.

## Exercise Repository

The hands-on exercises use a separate repository:

```bash
git clone https://github.com/dynamous-business/nextjs-feature-flag-exercise
cd nextjs-feature-flag-exercise
git checkout exercise-1
```

## Prerequisites

- Claude Code installed and configured
- GitHub account
- Node.js installed
- Git installed

## Key Takeaways

1. **Build Your AI Layer** - Rules, on-demand context, and skills compound over time
2. **PRD Then PIV** - Scope the work first, then iterate with Plan-Implement-Validate
3. **Evolve the System** - Every bug is an opportunity to improve your AI layer
4. **AI in CI/CD** - Automated review and security checks multiply your validation

---

*Cole Medin | Dynamous*
