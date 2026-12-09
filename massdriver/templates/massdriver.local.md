---
# Massdriver Plugin Settings
#
# Copy this file to your project's .claude/ directory:
#   cp templates/massdriver.local.md .claude/massdriver.local.md
#
# These settings customize how the Massdriver plugin behaves.

# Profile to use (from ~/.config/massdriver/config.yaml)
# Used by the `mass` CLI for publish/build steps. Does NOT affect the MCP
# server — see "Profile Configuration" below.
# The agent will ask you at session start, but you can pre-set it here.
# Leave blank to use default profile.
mass_profile: ""

# Production guard. On by default: the plugin BLOCKS provisioning,
# decommissioning and deletion (CLI and MCP) in environments matching
# production_pattern, and makes every configuration change or proposal there
# prompt for your approval. Plans are always allowed.
# Set to false to let production follow your organization's Massdriver
# permissions, policies and approvals like any other environment, so the
# plugin can do whatever your profile is allowed to do.
protect_production: true

# Regex pattern to identify production environments.
# Used only when protect_production is true.
#
# The pattern is substring-matched against the ENVIRONMENT SEGMENT of a
# slug only — never the whole slug and never free-text fields:
#   - instance slug myapp-prod-db      -> env segment "prod"    -> blocked
#   - env slug myapp-preprod           -> env segment "preprod" -> blocked (substring)
#   - instance slug myapp-testa-prodcache -> env segment "testa" -> allowed
#     (a component *named* prodcache does not trigger the guard)
# Anchor the regex if you want exact matching: "^(prod|production)$"
#
# Examples:
#   - "prod" matches: myapp-prod-db, production, prod-east, preprod
#   - "(prod|production)" matches: prod OR production
#   - "prd-.*" matches: prd-east, prd-west
production_pattern: (prod|production)

# Default project for test environments (optional)
# If set, bundle-dev agent will offer to create test envs here
default_test_project: ""
---

# Massdriver Settings

This file configures the Massdriver plugin for this project.

## Production Protection

With `protect_production: true` (the default), environments matching `production_pattern` are protected across BOTH the `mass` CLI and the Massdriver MCP tools:
- Cannot create `PROVISION` or `DECOMMISSION` deployments against them (`PLAN` dry-runs are allowed — they don't alter infrastructure)
- Cannot deploy, decommission or delete the environment, orphan its instances, or delete its resources or production-named projects
- Every configuration change (`update_instance`, secrets, remote references, `update_environment`, defaults, grants) and `propose_deployment` prompts for your approval

Set `protect_production: false` and production follows your organization's Massdriver permissions, policies and approvals like any other environment.

Regardless of this setting:
- `approve_deployment` is always blocked — approving proposed deployments is human-only
- `mass bundle publish` without `--development` is always blocked

Read-only operations (`get_*`, `list_*`, `compare_*`, `get_deployment_logs`, etc.) are auto-approved — they never trigger a permission prompt. `export_resource` is the one read that still prompts, since it returns unmasked secrets.

This file is resolved relative to the session working directory (`<cwd>/.claude/massdriver.local.md`). Subagents or worktrees running from a different directory fall back to the defaults (protection on, default pattern) unless the file exists there too.

## Test Environment Naming

The plugin creates test environments with the pattern `agent<RANDOM>`:
- `agentx7k2m9` - 6 random hex characters
- Environment full slug: `<project>-agent<random>` (e.g., `claude-agentx7k2m9`)
- Instance slugs: `<project>-<env>-<component>` (e.g., `claude-agentx7k2m9-postgres`)

**Important**: Instance slugs already include the project segment. Never double-prefix.

## Profile Configuration

If you have multiple Massdriver CLI profiles, set `mass_profile` to the one
this project should use. Profiles are defined in `~/.config/massdriver/config.yaml`.

Alternatively, the agent will ask you at the start of each session. For an
alternate profile the agent prefixes each command — `MASSDRIVER_PROFILE=<name>
mass bundle build` — because a standalone `export` does not survive between
Bash calls.

**This setting steers the `mass` CLI only.** The MCP server runs in a container
started when Claude Code launches, and takes its profile from the environment at
that moment. It never reads this file. If `mass_profile` names a different
profile than the one Claude Code was launched with, the CLI and the control
plane will target different organizations — the agent catches this by comparing
`get_viewer` against `mass whoami` at session start. To re-point the MCP server,
exit Claude Code, export `MASSDRIVER_PROFILE`, and start a new session.
