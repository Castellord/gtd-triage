# gtd-triage

A Claude Code skill that processes raw captures (voice transcripts, messages, email snippets, scattered notes) through a GTD triage pipeline and creates Linear issues via MCP.

## What it does

1. **Classifies** the capture — task, reference, or noise
2. **Formats** a clean verb-first title and description
3. **Routes** to the right Linear project with priority, due date, and context labels
4. **Deduplicates** by searching existing issues before creating
5. **Creates** the Linear issue automatically (or asks for confirmation if confidence is low)

If Linear MCP is not configured, the skill guides you through setup.

## Requirements

- [Claude Code](https://claude.ai/code)
- [Linear MCP](https://github.com/linear/linear/tree/master/packages/mcp) configured in Claude Code

## Install

### Option A — Install the .skill file

Download `gtd-triage.skill` and install it in Claude Code:

```
/install-skill gtd-triage.skill
```

### Option B — Slash command

Copy `SKILL.md` to your Claude commands directory:

```bash
cp SKILL.md ~/.claude/commands/gtd-triage.md
```

Then use `/gtd-triage` in any Claude Code chat.

## Setup Linear MCP

```bash
claude mcp add linear -e LINEAR_API_KEY=lin_api_YOUR_KEY -- npx -y @linear/mcp
```

Or add to `~/.claude/settings.json`:

```json
{
  "mcpServers": {
    "linear": {
      "command": "npx",
      "args": ["-y", "@linear/mcp"],
      "env": {
        "LINEAR_API_KEY": "lin_api_YOUR_KEY"
      }
    }
  }
}
```

## Usage

Just paste a raw capture into Claude Code:

```
надо не забыть позвонить Антону насчет контракта, срочно
```

Or use the slash command explicitly:

```
/gtd-triage купить оборудование для нового офиса, бюджет согласован
```

Claude classifies the capture and creates a Linear issue directly.

## Compound captures

Multiple items in one message are processed separately:

```
купить корм для кота, записаться к зубному, отправить Кате презентацию до вторника
```

→ Creates 3 Linear issues with appropriate projects, priorities, and labels.
