# Netlify Context and Tools

This repository contains public Netlify skills — factual platform reference for AI agents working with Netlify projects.

## Repository Structure

- `context/` — Steering guides (e.g., POWER.md for Kiro deployments)
- `.claude-plugin/` — Plugin marketplace config for Claude Code installation (VS Code agent plugins share this format and auto-detect `.claude-plugin/plugin.json`; no VS-Code-specific mirror is generated)
- `.cursor-plugin/plugin.json` — Cursor Marketplace manifest (hand-authored; `version` stamped by release-please). The listing at cursor.com/marketplace/netlify is built from this file. `logo` points at `assets/logo.svg`, and `mcpServers` points at `.mcp.json`, so the listing's logo and MCP server come from the same files the other plugins use
- `.grok-plugin/` — Plugin manifest for Grok Build (same plugin format as Claude Code; hand-authored, not generated)
- `.antigravity-plugin/plugin.json` — Google Antigravity plugin manifest (hand-authored; `version` stamped by release-please). Only the manifest lives in the dot-folder: Antigravity resolves `skills/`, `mcp_config.json`, and the Marketplace logo `assets/logo.svg` relative to the repo root. Check with `agy plugin validate .` (needs `agy` ≥ 1.4). Don't use `--strict`: newer `agy` warns that `.mcp.json` is never loaded (expected — it's the Claude Code/Grok config), and strict fails on any warning
- `mcp_config.json` — Netlify MCP server config for Antigravity (`serverUrl` format; mirrors `.mcp.json`)
- `.mcp.json` — Netlify MCP server config bundled with the Claude Code and Grok Build plugins (hosted HTTP endpoint; OAuth at runtime)
- `gemini-extension.json` — Gemini CLI extension manifest. `name`, `version` (stamped by release-please), and `mcpServers` are hand-authored; the `skills` array is auto-generated from `skills/` (do NOT edit it directly). Gemini CLI itself auto-discovers skills from the `skills/` directory, so the array is informational (gallery listing, readers)
- `skills/` — Netlify platform skills (source of truth for all agent formats)
- `agent-plugin/` — [Agent Plugins](https://agent-plugins.org) spec-compliant package (`plugin.json` + `mcp.json` + `skills/`). Root manifests are hand-authored; `agent-plugin/skills/` is auto-generated (do NOT edit directly)
- `openai/` — OpenAI Plugins (ChatGPT + Codex) overlay: `plugin.json` (merged over `agent-plugin/plugin.json` — `name: "netlify"` to match the registered OpenAI plugin, plus `extensions.com.openai` listing, review, publication metadata) and `assets/` (icon, logo, screenshots). Hand-authored
- `cursor/rules/` — Auto-generated Cursor `.mdc` rule files (do NOT edit directly)
- `codex/` — Auto-generated Codex skills and `AGENTS.md` router (do NOT edit directly)
- `scripts/build-cursor-rules.sh` — Converts `skills/` → `cursor/rules/`
- `scripts/build-codex-skills.sh` — Copies `skills/` → `codex/` and generates `AGENTS.md`
- `scripts/build-agent-plugin.sh` — Mirrors `skills/` → `agent-plugin/skills/`
- `scripts/build-gemini-extension.sh` — Rewrites the `skills` array in `gemini-extension.json` from `skills/*/SKILL.md` (sorted; requires `jq`)
- `scripts/check-skills.mjs` — CI check that every `skills/netlify-*/` folder is listed in `skills/CLAUDE.md` and contains only files the build scripts carry (`SKILL.md` plus flat `references/*.md`)
- `scripts/build-openai-plugin.mjs` — Builds the OpenAI submission ZIP (`npm run build:openai` → `build/openai/netlify-<version>.zip`) from `agent-plugin/` + `openai/`, validating it against OpenAI's submission rules (no `apps`/`.app.json` or hooks, field lengths, assets present). Local only; upload is manual
- `scripts/build-manifest.mjs` — Generates `manifest.json` (skill names, statuses, per-skill `version` and `history` derived from git tags, prior names, per-file hashes, `tree_hash`, docs provenance) from `skills/`, `.ctx-gen/`, and `skill-registry.json`
- `scripts/build-hosted.mjs` — Materializes every release tag into `dist/` (`manifest.json`, `skills/`, `versions.json`, `v/<version>/…`) for the hosted site
- `scripts/fetch-skill.mjs` — Zero-dependency reference client: install skills (`--skill`/`--all`) from a release directory (`--source`) or the hosted site (`--host`) with hash verification; `--check` a local skills dir against the manifest; `--update` applies the sync rules (stale → replace, modified → keep unless `--reset`, renamed → migrate, deprecated → delete, edited copies kept unless `--reset`)
- `bin/netlify-skills.mjs` — The `netlify-skills` command shipped in `@netlify/skills` (`npx @netlify/skills@latest add|check|update`); installs from the package's own bundled release by default, `--host` for the hosted manifest, into the agent directory found in the project or the one `--agent`/`--dest` names; thin wrapper over `fetch-skill.mjs`
- `skill-registry.json` — Hand-maintained prior names and deprecations that the manifest cannot derive from `skills/`
- `netlify.toml` — Hosted-site config (publish dir, cache headers); deployed by `.github/workflows/release-please.yml`, not by a Git-connected build
- `.github/workflows/release-please.yml` — Cuts releases and publishes each tag to npm (`@netlify/skills`, Trusted Publishing tied to this filename) and then to the hosted Netlify site; also the manual re-publish entry point, guarded to real release tags on main
- Sync PR closes (merged or not) reach context-hub through a repo webhook (Settings → Webhooks, `pull_request` events only), not a workflow (EX-4351). The hub checks GitHub's signature and ignores everything but closes of `ctx-pipeline/agent-context-sync`. Don't bring back a `pull_request_target` workflow: GitHub blocks that trigger in public repos, and a test fails on it
- `.github/workflows/build-generated-outputs.yml` — Rebuilds `cursor/`, `codex/`, `agent-plugin/skills/`, and the `gemini-extension.json` skill list from `skills/` and commits them in a single step (on push to main and on PRs), so the generated outputs always stay in parity with `skills/`

## Skills

The `skills/` directory contains skills covering Netlify platform primitives. See `skills/CLAUDE.md` for a guide on when to use each skill.

## Cursor Rules

The `cursor/rules/` directory is **auto-generated** from `skills/` and must never be edited directly. A GitHub Actions workflow rebuilds these files whenever `skills/` changes — committing them on same-repo PRs and on push to `main` (fork PRs are verified, not auto-committed). To rebuild locally:

```bash
bash scripts/build-cursor-rules.sh
```

## Contributing

Skills should be factual and platform-focused — not opinionated about frameworks, ORMs, or workflow preferences. They help any agent work correctly with Netlify primitives.

Each skill follows the standard SKILL.md format with YAML frontmatter (`name` and `description`). Keep SKILL.md files under 500 lines. Use `references/` subdirectories for detailed content. A new skill needs a `` `netlify-<name>/SKILL.md` `` line in `skills/CLAUDE.md` (the router Cursor and Codex read), or CI fails.

**Renaming or retiring a skill:** add the old name to `skill-registry.json` (`prior_names` on the successor, or a `deprecated` entry when there is no successor). The hosted manifest reads it so syncing clients can map or delete the old copy.

**Important:** Always edit files in `skills/`. Never edit files in `cursor/rules/`, `codex/`, or `agent-plugin/skills/`, or the `skills` array in `gemini-extension.json` — they are overwritten by CI.

**Don't commit contributor-only skills.** `npx skills add netlify/context-and-tools` discovers any `SKILL.md` in the repo (including `.claude/skills/`) and installs it for users. Contributor tooling comes in as a plugin instead: `.claude/settings.json` enables Anthropic's `skill-creator` plugin, and Claude Code prompts you to install it when you trust this folder. Use it when creating or editing a skill.
