# ai-kit-personal

My personal skills, agents and tools — one Git repo that **Claude Code**, **GitHub Copilot CLI**
and **VS Code (Copilot Chat)** all subscribe to. No clone needed to use it; clone only to edit.

| | |
|---|---|
| Marketplace name | `ai-kit-personal` |
| Plugins | `personal-general` |
| Install ID | `personal-general@ai-kit-personal` |

```
.claude-plugin/marketplace.json          ← catalog of plugins in this repo
plugins/personal-general/
  .claude-plugin/plugin.json             ← plugin manifest (no "version" → every commit is an update)
  skills/storytelling-voice/SKILL.md     ← dummy skill (Made to Stick SUCCES)
```

> This repo is private. Every tool clones it with **your Git credentials** — make sure
> `gh auth login` (HTTPS) or your SSH key works for github.com on the device.

---

## Setup — once per device

### Claude Code
```sh
claude plugin marketplace add m-gl/ai-kit-personal
claude plugin install personal-general@ai-kit-personal --scope user
```
Then turn on auto-update: run `/plugin` → **Marketplaces** → `ai-kit-personal` → enable auto-update
(off by default for non-Anthropic marketplaces).

### GitHub Copilot CLI
```sh
copilot plugin marketplace add m-gl/ai-kit-personal
copilot plugin install personal-general@ai-kit-personal
```
Then turn on auto-update: in `~/.copilot/settings.json` set `"autoUpdate": true` on the
`ai-kit-personal` entry under `extraKnownMarketplaces`.

### VS Code (Copilot Chat)
1. Settings → enable `chat.plugins.enabled` (may be managed by your org).
2. Add `m-gl/ai-kit-personal` to `chat.plugins.marketplaces`.
3. Agent Customizations editor (or Extensions view, search `@agentPlugins`) → install `personal-general`.

### Claude mobile app (phone)
Mobile only sees skills on your claude.ai account, so upload once:
zip `plugins/personal-general/skills/storytelling-voice/` → claude.ai → Settings → Skills → Upload.
Re-upload manually when that skill changes.

---

## Every day

Nothing to do. Ask in plain language (e.g. *"make this announcement stickier"*) and the skill loads.
Or call it directly: Claude Code `/personal-general:storytelling-voice`, Copilot `/storytelling-voice`.

| | Claude Code | Copilot CLI | VS Code |
|---|---|---|---|
| What's loaded | `/plugin` → Installed, `/skills` | `copilot plugins list` | Agent Customizations |
| Updates | background; apply with `/reload-plugins` or new session | at session start (with autoUpdate) | automatic |
| Force update | `claude plugin marketplace update ai-kit-personal` then `claude plugin update personal-general@ai-kit-personal` | `copilot plugin marketplace update ai-kit-personal` then `copilot plugin update personal-general` | — |

## Turning things off (occasionally)

| | Claude Code | Copilot CLI | VS Code |
|---|---|---|---|
| Whole plugin | `claude plugin disable personal-general@ai-kit-personal` (add `--scope local` for one repo only) | `copilot plugin disable personal-general` | Agent Customizations → Plugins → Disable |
| One skill | disable the plugin (per-skill overrides don't apply to plugin skills) or add a deny rule in `/permissions` | `copilot plugins disable storytelling-voice --skill` | Agent Customizations → Skills |
| Re-enable | `enable` instead of `disable` | same | same |

---

## Growing it — rules

1. **New skill → put it in an existing plugin** (`personal-general` by default).
   Subscribers get it with the next update, zero steps on their side.
2. **New plugin only when it needs its own on/off switch** — e.g. it brings an MCP server,
   is heavy, or is only relevant for some work. Each new plugin costs **one install command
   per device**, so add it to `marketplace.json` *and* to the Setup section above.
3. **Skill folder = `skills/<kebab-name>/SKILL.md`.** `name` must match the folder;
   `description` says *when* to use it (that's what triggers it).
4. **MCP servers** go in the plugin's `.mcp.json`, never inside a skill.
5. **Agents** go in `plugins/<plugin>/agents/<name>.md` in Claude format (VS Code reads it too).
6. **Don't put `version` in `plugin.json`** — every commit to `main` is then an update.
7. **No changing data in the kit** (test results, logs) — it would push an update to every
   device on every run. Point to where the data lives instead.
8. **Push = release.** Anything merged to `main` reaches all devices; use a branch for drafts.

---

## PoC checklist

| # | Check | Claude Code | Copilot CLI | VS Code |
|---|---|---|---|---|
| 1 | Private marketplace adds & installs | ☐ | ☐ | ☐ |
| 2 | Skill triggers from plain language (marker line appears) | ☐ | ☐ | ☐ |
| 3 | Bump `rev` in SKILL.md, push, new rev appears without a `version` bump | ☐ | ☐ | ☐ |
| 4 | Disable / re-enable plugin and skill | ☐ | ☐ | ☐ |
| 5 | Works on laptop A, laptop B, workstation C | ☐ | ☐ | ☐ |
| 6 | Skill works in the Claude mobile app | ☐ | n/a | n/a |
