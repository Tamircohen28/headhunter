# Platform targets

HeadHunter supports **four targets**. Canonical version pins live in
[platform-targets.json](platform-targets.json).

| Platform | Min supported | Validated against | Latest known | Install guide |
|----------|---------------|-------------------|--------------|---------------|
| Claude Code | 2.0.0 | 2.1.220 | 2.1.220 | [claude-code.md](../../user/install/claude-code.md) |
| Cursor | 3.14.7 | 3.14.7 | 3.14.7 | [cursor.md](../../user/install/cursor.md) |
| Codex | 0.40.0 | 0.146.0 | 0.146.0 | [codex.md](../../user/install/codex.md) |
| OpenCode | 1.16.2 | 1.18.11 | 1.18.11 | [opencode.md](../../user/install/opencode.md) |

Every floor carries a `supported_min_source` in the JSON explaining how it was derived.
Two used to be fiction:

- **Claude Code** was pinned at `1.0.0` — a placeholder never validated against anything.
  The floor is now 2.0.0, where the `.claude-plugin/plugin.json` manifest format this
  repo ships stabilised.
- **Cursor** was pinned at `0.45.0`, a version that predates Cursor's plugin system
  entirely. Cursor's own docs state no minimum version for plugins, so the floor is now
  the version this repo was actually validated against.

## Capabilities by target

| Capability | Claude Code | Cursor | Codex | OpenCode |
|------------|:---:|:---:|:---:|:---:|
| Skills | ✅ | ✅ | ✅ | ✅ |
| Subagents | ✅ | ✅ | ✅ | ⚠️ adapters |
| Slash commands | ✅ | ✅ | ✅ | ❌ |
| Hooks | ✅ | ❌ | ✅ | ❌ |
| MCP server | ✅ | ✅ | ✅ | ⚠️ hand-wired |
| Marketplace install | ✅ | ✅ | ✅ | ❌ |

The CRM itself — everything under `scripts/` — is plain Node and behaves identically on
all four. Only the agent surface differs.

OpenCode's gaps are recorded individually under `targets.opencode.capability_gaps` in the
JSON, each with a reason. Two are worth reading before assuming parity: OpenCode exposes
**no `websearch` tool** (verified via `opencode debug agent`), and its agent `tools` field
is an **enable/disable overlay rather than a whitelist**.

## Manifest paths

| Target | Marketplace manifest | Plugin manifest |
|--------|---------------------|-----------------|
| Claude Code | `.claude-plugin/marketplace.json` | `.claude-plugin/plugin.json` |
| Cursor | none — manifest imported directly | `.cursor-plugin/plugin.json` |
| Codex | `.agents/plugins/marketplace.json` | `.codex-plugin/plugin.json` |
| OpenCode | none | `opencode.json` + `.opencode/agent/` |

Codex resolves its marketplace at `.agents/plugins/marketplace.json`, **not**
`.codex-plugin/marketplace.json` — a common and silent misconfiguration.

## OpenCode agent adapters

`agents/*.md` use Claude Code frontmatter (`tools` as a comma string, bare model ids).
OpenCode rejects both. `scripts/build-opencode-agents.sh` translates them into
`.opencode/agent/`, and the output is committed so a clone needs no build step.

```bash
make opencode-agents         # regenerate
make check-opencode-agents   # fail on drift (runs inside make agent:check)
```

## Keeping this current

`schema_version` is 2. The `supported_targets` array is what
`scripts/check-platform-targets.sh` enforces — adding a target there makes the gate
require its README badge and version fields.

- `make platform-targets-sync` refreshes `latest_known` from npm for the npm-distributed
  targets. **Cursor has no public version endpoint** — bump it by hand.
- `make platform-targets-assert` fails when `latest_known` has moved past
  `validated_against`, i.e. when a target shipped a release nobody re-validated on.
- `make check-platform-targets` runs as part of `make agent:check` and enforces that the
  README badges match `validated_against`.

Update `platform-targets.json`, the README badge row, and this file together when
adopting new platform APIs. Agents run `make platform-targets-sync` before PR.
