# Platform capability equivalence

Maps Claude Code features to their Cursor, Codex, and OpenCode equivalents for
**HeadHunter** — the four targets this repo supports.

Platform tool versions: [`../engineering/build-and-release/platform-targets.md`](../engineering/build-and-release/platform-targets.md).
Per-target install guides: [`../user/install/`](../user/install/README.md).

## Instructions

| Capability | Claude Code | Cursor | Codex | OpenCode |
|------------|-------------|--------|-------|----------|
| Repo policy | `CLAUDE.md` → `@AGENTS.md` | `.cursor/rules/*.mdc` → `AGENTS.md` | `AGENTS.md` | `AGENTS.md` (read natively) |

## Skills

| Capability | Claude Code | Cursor | Codex | OpenCode |
|------------|-------------|--------|-------|----------|
| Bundled skills | `skills/` via `.claude-plugin/plugin.json` | same paths in `.cursor-plugin/plugin.json` | same paths in `.codex-plugin/plugin.json` | `skills.paths` in `opencode.json` — no manifest |

Skill *bodies* are identical on all four. Only discovery and invocation differ: OpenCode
matches skills by description (model-invoked) rather than exposing slash commands.

## Subagents

| Capability | Claude Code | Cursor | Codex | OpenCode |
|------------|-------------|--------|-------|----------|
| 14 subagents | `agents/*.md` | `agents/*.md` | `agents/*.md` | `.opencode/agent/*.md`, generated from `agents/` |

**OpenCode substitute:** its agent frontmatter schema is incompatible — `tools` must be an
object of tool → bool and `model` must be provider-prefixed. `scripts/build-opencode-agents.sh`
translates the files and the output is committed; `make check-opencode-agents` fails on
drift.

## MCP servers

| Capability | Claude Code | Cursor | Codex | OpenCode |
|------------|-------------|--------|-------|----------|
| Stubs | `.mcp.json` | `.cursor/mcp.json` (Cursor-native) + plugin `mcpServers` | `mcpServers` in `.codex-plugin/plugin.json` + `.codex/config.toml` | hand-declared under `mcp` in `opencode.json` |

Fill `${ENV_VAR}` placeholders locally — never commit tokens.

**OpenCode substitute:** `.mcp.json` is not read at all, and its config syntax differs —
`command` is an array, `type` is required, and interpolation is `{env:VAR}` rather than
`${VAR}`. See [`../user/install/opencode.md`](../user/install/opencode.md).

## Hooks / lifecycle automation

| Capability | Claude Code | Cursor | Codex | OpenCode |
|------------|-------------|--------|-------|----------|
| Session hooks | `hooks/hooks.json` (data protect, briefing, backup) | No native `hooks.json` — use scoped `.mdc` rules + `AGENTS.md` discipline | `hooks` field in `.codex-plugin/plugin.json` | No `hooks.json` equivalent — JS/TS plugin modules only |

**Cursor substitute:** enforce data-protection rules via `.cursor/rules/headhunter.mdc` and
never hand-edit `data/*.json` (use `scripts/crud.js`).

**OpenCode substitute:** same discipline, enforced by `AGENTS.md` rather than a hook. The
`scripts/protect-data.js` guard still applies whenever the CRUD CLI is used.

## Marketplace install

| Capability | Claude Code | Cursor | Codex | OpenCode |
|------------|-------------|--------|-------|----------|
| Standalone install | `.claude-plugin/marketplace.json` | Import from Repo (reads `.cursor-plugin/plugin.json`) | `.agents/plugins/marketplace.json` | ❌ none — clone + `skills.paths` |

## Documented asymmetries

| Feature | Notes |
|---------|-------|
| Slash commands | `commands/*.md` are exposed on Claude Code, Cursor, and Codex. OpenCode invokes skills by description instead. |
| Web search | Claude Code, Cursor, and Codex expose a web-search tool. **OpenCode does not** — `job-discoverer`, `topic-researcher`, and `network-researcher` degrade to `webfetch` on explicit URLs. |
| Agent tool restriction | Claude Code's `tools:` is a whitelist. OpenCode's is an enable/disable overlay on the default set, so its agents see more tools. |
| Official Gmail/Calendar MCP | Authenticate via Claude Code `/mcp` UI |

These asymmetries are intentional and tracked under `targets.opencode.capability_gaps` in
[`platform-targets.json`](../engineering/build-and-release/platform-targets.json). Skill
and policy parity is maintained across all four platforms; **the CRM itself — everything
under `scripts/` — is plain Node and behaves identically everywhere.**
