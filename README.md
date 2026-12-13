# claude-paper-agents

Claude Code agents for scientific papers, packaged as a plugin.

| Agent | What it does |
|---|---|
| `paper-reviewer` | Writes a referee-style review: summary, major and minor issues, recommendation. |
| `paper-summarizer` | Writes a one-page summary: goal, method, key results, conclusions. |

Both work on a LaTeX paper (they find the main `.tex` file and follow its
`\input`/`\include` lines) or on a PDF. They only read files; they never
edit the paper.

## Install (once, in Claude Code on your computer)

```
/plugin marketplace add erezetzion/claude-paper-agents
/plugin install paper-tools@claude-paper-agents
```

## Use

Open Claude Code in a paper's folder or repository and ask:

- "use the paper-reviewer agent to review this paper"
- "use the paper-summarizer agent to summarize this paper"

## Use in cloud sessions for one paper repository

Add this file to the paper's repository as `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "claude-paper-agents": {
      "source": { "source": "github", "repo": "erezetzion/claude-paper-agents" }
    }
  },
  "enabledPlugins": { "paper-tools@claude-paper-agents": true }
}
```
