# Install — OpenCode

| | |
|---|---|
| **Validated against** | OpenCode **1.18.11** |
| **Minimum supported** | **1.16.2** |
| **Plugin manifest** | none — OpenCode has no plugin format |
| **Repo config** | `opencode.json` (`skills.paths`) + `.opencode/agent/` |
| **Official docs** | [Skills](https://opencode.ai/docs/skills/) · [Agents](https://opencode.ai/docs/agents/) · [MCP servers](https://opencode.ai/docs/mcp-servers/) · [Config schema](https://opencode.ai/config.json) |

Check your version:

```bash
opencode --version
```

> **OpenCode has no plugin marketplace and no plugin manifest.** There is nothing to
> `install` — OpenCode reads skills and agents straight off disk. So this target is a
> clone plus a little wiring, and it stays current with `git pull` rather than an update
> command.

## Prerequisites

- OpenCode 1.16.2 or newer (1.18.11 is what this release was validated on)
- Node.js ≥ 18 — the CRM scripts run on it

## Step 1 — Clone

```bash
git clone https://github.com/TamirCohen28/headhunter.git
cd headhunter
node --version    # must be >= 18
```

No build step: the CRM uses Node's standard library and the OpenCode agent adapters are
committed.

## Step 2 — Make the skills visible

Two ways. Pick one.

### Method A — run from inside the clone (nothing to configure)

This repo ships its own [`opencode.json`](../../../opencode.json) declaring
`"skills": { "paths": ["skills"] }`, and OpenCode reads `.opencode/agent/` from the
project root. Running `opencode` from the clone works with no extra setup:

```bash
cd /path/to/headhunter
opencode
```

### Method B — global symlink (skills available in every project)

OpenCode auto-scans `~/.config/opencode/skill/`:

```bash
mkdir -p ~/.config/opencode
ln -s "$PWD/skills" ~/.config/opencode/skill
```

To also get the subagents everywhere, symlink them too:

```bash
ln -s "$PWD/.opencode/agent" ~/.config/opencode/agent
```

### Method C — per-project via `skills.paths`

To use HeadHunter from a different workspace, point that project's `opencode.json` at the
clone with an **absolute** path:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "skills": {
    "paths": ["/absolute/path/to/headhunter/skills"]
  }
}
```

## Step 3 — Wire the Notion MCP server (optional)

OpenCode does **not** read `.mcp.json`. If you use the Notion integration, declare it
yourself in `~/.config/opencode/opencode.json` (global) or a project `opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "notion": {
      "type": "local",
      "command": ["bash", "/absolute/path/to/headhunter/hooks/notion-mcp.sh"],
      "enabled": true,
      "environment": {
        "NOTION_TOKEN": "{env:NOTION_TOKEN}"
      }
    }
  }
}
```

Shape notes that OpenCode is strict about, and that differ from the other three targets:

- `command` is an **array of strings**, never one string.
- `type` is required (`"local"` for a stdio server).
- Interpolation is `{env:VAR}` — the shell-style `${VAR}` used in `.mcp.json` is **not**
  substituted here.
- Paths must be absolute; `${CLAUDE_PLUGIN_ROOT}` means nothing on this target.
- An unknown top-level key is a hard `ConfigInvalidError`, not a warning.

Config is read once at startup and is not hot-reloaded — quit and restart OpenCode after
editing it.

Skip this step entirely if you don't use Notion. Every integration is opt-in and the CRM
works without any of them.

## Verify

```bash
opencode debug skill
```

All 16 skills should appear with a `location` under your clone:

```
application-assistant · cv-optimizer · follow-up · gmail-status-scan ·
headhunter-core · integrations · interview-brief · interview-prep ·
interview-research · job-discovery · job-scanner · mock-interview ·
network-finder · pipeline · salary-negotiation · scaffold-base44-app
```

Then confirm an agent adapter resolved:

```bash
opencode debug agent job-scorer
```

The `model` field should come back as
`{"providerID": "anthropic", "modelID": "claude-sonnet-4-6"}`. A bare
`claude-sonnet-4-6` with no provider would have been rejected — see below.

> If you wired the MCP server and want to check it, `opencode debug config` prints the
> resolved config. Don't paste that output anywhere shared: `{env:...}` placeholders are
> resolved before printing, so your `NOTION_TOKEN` appears verbatim.

## Agent adapters — why `.opencode/agent/` exists

OpenCode validates agent frontmatter strictly and refuses to start on a bad field. The
14 files under `agents/` use Claude Code's schema, which OpenCode rejects:

| Field | Claude Code | OpenCode |
|-------|-------------|----------|
| `tools` | comma string — `WebSearch, Read` | object of tool → bool |
| `model` | bare id — `claude-sonnet-4-6` | provider-prefixed — `anthropic/claude-sonnet-4-6` |

`scripts/build-opencode-agents.sh` translates them, and the output is **committed** under
`.opencode/agent/` so installing from a clone needs no build step. Regenerate after
editing anything in `agents/`:

```bash
make opencode-agents
```

`make check-opencode-agents` (part of `make agent:check`) fails if the two drift apart.

## Usage differences

**Skills are model-invoked**, not slash commands. Instead of typing `/headhunter:apply`,
ask for the thing:

> "Tailor my CV and write a cover letter for this backend role at Monday."

OpenCode matches the request against skill descriptions and loads `application-assistant`
itself. The skill bodies are identical across all four targets — only the invocation
differs.

**The CRM scripts are unchanged.** Everything under `scripts/` is plain Node and behaves
the same on every target:

```bash
node scripts/crud.js seed
node scripts/dashboard.js
node scripts/pipeline-run.js
```

## What does not port

| Feature | OpenCode | Why |
|---------|:---:|-----|
| Skills | ✅ | Read natively from disk |
| Subagents | ⚠️ | Work, via the committed `.opencode/agent/` adapters |
| CRM scripts | ✅ | Plain Node — target-independent |
| MCP server | ⚠️ | Works, but wired by hand — `.mcp.json` is ignored |
| Slash commands | ❌ | Skills are model-invoked; `commands/*.md` are not exposed |
| Hooks | ❌ | No `hooks.json` equivalent — OpenCode automates via JS/TS plugin modules only |
| Web search | ❌ | OpenCode exposes no `websearch` tool (see below) |
| Marketplace install | ❌ | No plugin marketplace exists |
| One-command update | ❌ | `git pull` |

### Two behavioural gaps worth knowing

**No web search.** `opencode debug agent` shows the available tool set as `bash`, `read`,
`glob`, `grep`, `edit`, `write`, `task`, `webfetch`, `todowrite`, `skill` — there is no
`websearch`. The agents that lean on it — `job-discoverer`, `topic-researcher`,
`network-researcher` — degrade to `webfetch` against URLs you supply. Job discovery and
deep research are meaningfully weaker on this target; use Claude Code or Codex for those
flows.

**`tools` is an overlay, not a whitelist.** In Claude Code, `tools: WebSearch, Read`
restricts an agent to exactly those two. In OpenCode the same object enables tools on top
of the default set rather than replacing it, so an OpenCode agent sees more tools than its
Claude Code counterpart. This is an OpenCode semantic, not something the adapters can fix.

## Update

```bash
cd /path/to/headhunter
git pull
make opencode-agents    # only if agents/ changed
```

Restart OpenCode.

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `opencode debug skill` shows none of the 16 skills | The symlink or `skills.paths` entry is wrong. `skills.paths` must point at the directory *containing* the per-skill folders, and paths outside the project must be absolute. |
| `ConfigInvalidError` on startup | Almost always the MCP block: `command` must be an array and `type` is required. Start with `OPENCODE_DISABLE_PROJECT_CONFIG=1 opencode` to get in and fix the file. |
| An agent fails to load | `.opencode/agent/` drifted from `agents/`. Run `make opencode-agents`. |
| Config edits appear to do nothing | Config is loaded once at startup. Quit and relaunch. |
| Skills from unrelated projects show up | Expected: OpenCode also scans `~/.claude/skills/` and `~/.agents/skills/`. Set `OPENCODE_DISABLE_EXTERNAL_SKILLS=1` to suppress. |
| An agent ignores its tool restrictions | Expected — see "`tools` is an overlay" above. |

More: [troubleshooting.md](../troubleshooting.md).
