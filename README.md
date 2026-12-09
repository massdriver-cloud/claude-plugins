# Massdriver Plugin for Claude Code

Build infrastructure bundles for [Massdriver](https://www.massdriver.cloud) — a platform orchestrator for governed infrastructure change that turns Terraform, OpenTofu, and Helm into reusable capabilities developers and AI agents can request through the same controlled path.

Describe what you want, and Claude designs the bundle, deploys it to a throwaway environment, and iterates until it's working and compliant. It drives Massdriver through the [MCP server](https://github.com/massdriver-cloud/mcp-server), which the plugin registers for you — that's why Docker is a prerequisite alongside the `mass` CLI.

## Installation

```bash
# Add the marketplace
/plugin marketplace add massdriver-cloud/claude-plugins

# Install the plugin
/plugin install massdriver@massdriver
```

### MCP server setup

The plugin launches the [Massdriver MCP server](https://github.com/massdriver-cloud/mcp-server) via a bundled script ([scripts/run-mcp-server.sh](massdriver/scripts/run-mcp-server.sh)) that runs the official Docker image — no local binary or language toolchain needed. The only prerequisite is **Docker** installed and running (Docker Desktop on macOS/Windows, Docker Engine on Linux).

The script runs the container as your user with `--pull always`, so every Claude Code session starts on the newest published image (an up-to-date image is a fast metadata check, not a re-download), and your `~/.config/massdriver` is mounted read-only when it exists. Both auth modes work out of the box:

```bash
# Option A — environment variables (take precedence):
export MASSDRIVER_API_KEY="your-api-key"
export MASSDRIVER_ORGANIZATION_ID="your-org-id"
export MASSDRIVER_URL="https://api.massdriver.cloud"  # optional; only for self-hosted instances

# Option B — profiles: nothing to do. Your ~/.config/massdriver/config.yaml is
# mounted into the container; the `default` profile is used unless you export
# MASSDRIVER_PROFILE=<name>.
```

**Export before you launch Claude Code.** The MCP server is a container started once at
session start, and it inherits these variables from the environment Claude Code itself was
launched with. Nothing set afterwards can reach it — not a shell `export` (Claude Code's Bash
calls are separate, non-persistent shells), and not `mass_profile` in
`.claude/massdriver.local.md`, which only the agent reads. To change organization or profile,
exit Claude Code, export, and start a new session.

Optionally pre-pull before your first session to skip the initial download delay: `docker pull massdrivercloud/mcp-server`.

Verify with `/mcp` in Claude Code — the `massdriver` server should be listed with its tools.

**Troubleshooting:**
- Server shows as failed → the launcher prints the exact reason to stderr (visible via `claude --debug` or the `/plugin` Errors tab): Docker not installed, daemon not running, or missing credentials in the shell that launched Claude Code.
- On native Windows (non-WSL), the launcher requires bash — run Claude Code inside WSL, or override the `massdriver` server in your project `.mcp.json` with a plain `docker` command.

## Commands

### `/massdriver:develop` - Full Bundle Development

Interactive workflow for creating and testing bundles with deploy loop and compliance remediation.

```
/massdriver:develop PostgreSQL database for application backends with dev/staging/prod presets
```

```
/massdriver:develop S3 bucket for static asset storage with CloudFront CDN
```

**What it does:**
1. Gathers your design intent (UX, constraints, connections)
2. Scaffolds the bundle with best practices
3. Sets up a project and an ephemeral test environment
4. Adds the bundle to the project's blueprint, so every environment gets an instance
5. Deploys it, streaming the logs as they happen
6. Iterates: code change → republish → redeploy, until it works
7. Remediates compliance findings automatically
8. Tears the infrastructure down, then journals what was tested on the environment

### `/massdriver:test-upgrade` - Day 2 Upgrade Testing

Validate bundle version upgrades by forking the production environment and copying its instance config to a test environment.

```
/massdriver:test-upgrade api-prod-database 1.3.0
```

Instance identifier format `{project}-{environment}-{component}`.

**What it does:**
1. Forks production into a test environment, carrying its config across (secrets, remote references, and environment defaults are opt-in)
2. Diffs the fork against prod to confirm it's a faithful mirror, low-scaling any dependencies that don't need to match
3. Deploys the current version as a baseline
4. Bumps to the target version, redeploys, and reports exactly what changed — bundle version and param-level diff
5. Tells you whether the upgrade is safe to roll out, then tears the test environment down

### `/massdriver:gen` - Quick Scaffolding

Generate a bundle without the deploy loop.

```
/massdriver:gen RDS MySQL for OLTP workloads
```

### `/massdriver:import` - Import Existing Cloud Resources

Bring cloud infrastructure that already exists (created by hand, by another IaC tool, or in
another account) under Massdriver. The command asks **how** you want to import, then the agent
runs the matching workflow.

```
/massdriver:import existing production RDS Postgres instance created by hand
```

**Three paths (you choose up front):**
1. **New bundle** — author a new reusable bundle, publish it, add it to the blueprint, then
   `tofu import` the resource into that instance's managed state.
2. **Existing bundle** — reuse a published bundle, create/pick an undeployed instance, then
   import into its managed state.
3. **Register resource only** — create an imported Massdriver resource so other components can
   connect to it, with no IaC and no lifecycle management.

Paths 1 and 2 put the resource under Massdriver's IaC management; path 3 only makes it
referenceable. Bundles have to stay reusable, so adoption uses the imperative `tofu import`
command against the instance's Massdriver-managed HTTP state backend — **not `import {}`
blocks**, which would hardcode one cloud resource ID into source shared by every instance. The
import runs locally, but the plan runs in Massdriver's provisioner — never `tofu plan` locally,
where credentials and compliance checks don't apply. The agent loops import → publish → re-plan
until the plan comes back clean, then proposes a deployment with the params that planned clean.
Nothing deploys until you approve that proposal.

> Not to be confused with `mass bundle import`, which scans a bundle's IaC for variables not yet
> exposed as Massdriver params.

### `/massdriver:architect` - Citizen Developer App Design (experimental)

Turn a plain-language app idea into a governed Massdriver project: the agent probes the
(grant-filtered) platform catalog, recommends project layout/bundles/runtime (decisively — it
states its reasoning rather than asking), builds and publishes the app bundle directly to the
platform, and promotes through environments gated by your permissions. If a needed capability
has no granted bundle, it tells the user exactly what to request from their DevOps team instead
of improvising infrastructure.

```
/massdriver:architect a serverless API that resizes uploaded images and stores them in S3
```

## How It Works

- **Design once, deploy everywhere.** A component is added to a project's blueprint one time; every environment automatically gets an instance of it. Wire one component's output to another's input and the connection follows into each environment.
- **Deploy and watch in one step.** Every deploy streams its logs back, so Claude sees failures and Checkov findings as they happen and can act on them without you relaying output.
- **Dry runs are always safe.** Plans never touch infrastructure and are allowed anywhere, including production — so Claude can check its work before proposing a change.
- **Development releases stay out of everyone's way.** Publishing with `--development` and pinning a test instance to `latest+dev` means your iteration never reaches instances on stable. Every deployed instance on a `+dev` channel deploys each development release of its bundle, so Claude checks who else is on the channel before it publishes. A development release also locks a repository's `0.0.0` against further republishing, so Claude asks before dev-publishing into a repository that still relies on it.
- **Day 2 is covered.** Fork production into a test environment, upgrade it, diff the result, and roll back if it regresses. Changes that need sign-off can be *proposed* instead of applied, for a human to approve.
- **Environment-scale operations.** Deploy or decommission a whole environment in dependency order, or mirror one instance's config onto another with overrides.

## What This Plugin Does

This plugin helps platform engineers create and test Massdriver bundles — reusable IaC modules that package OpenTofu, Terraform, or Helm with input schemas, resource type contracts, and operational policies.

**Capabilities:**
- **Interactive development**: Full deploy loop with compliance remediation
- **Brownfield import**: Adopt cloud resources that already exist into bundles, or register them so other components can connect to them
- **Upgrade testing**: Validate version upgrades against a faithful copy of your production config before rolling them out
- **Safety guardrails**: Blocks non-development publishes, production deploys and teardown, and automated deployment approval, and asks before any production configuration change — across BOTH `mass` CLI commands and MCP tool calls. The production guard can be turned off with `protect_production: false`
- **Compliance automation**: Iterates until Checkov findings are resolved
- **GraphQL reference**: Multi-entity queries for when one query beats a chain of tool calls
- **Topology design**: The `topology` skill finds the canvas, environments, short-lived environments and shared projects for each project, then creates the projects and environments after you approve, if you have access
- **Any cloud**: Provider, naming, tagging and deletion protection patterns for AWS, GCP, Azure and Kubernetes, including deployment identity tokens (OIDC)
- **Wiring and deploy order**: Reads each bundle's dependencies and resources to order deployments, grants shared resources before using them as environment defaults or remote references, and deploys in small batches
- **Credentials stay out of the chat**: Claude sends you to import credentials in the Massdriver UI and never handles the secret values
- **Teardown**: Takes environments down in reverse dependency order and clears the defaults and references that block a decommission
- **Stash widgets**: Writes well-known `md/v1/*` stash keys after checking them against their schemas

## When It Activates

The plugin auto-activates when:
- Working in `bundles/`, `resource-type/`, `platforms/`, or `projects/` directories
- Editing `massdriver.yaml` files
- Asking about bundles, resource types, components, instances, connections, or Massdriver patterns
- Requesting to create, develop, or test bundles
- Asking which bundles go in which project, or what environments a project needs (`topology` skill)

## Plugin Contents

```
claude-plugins/
├── .claude-plugin/
│   └── marketplace.json
└── massdriver/
    ├── .claude-plugin/
    │   └── plugin.json
    ├── .mcp.json                   # Points at the MCP launcher script
    ├── scripts/
    │   ├── run-mcp-server.sh       # Runs the Massdriver MCP server via Docker
    │   ├── massdriver-safety-check.sh  # Deterministic PreToolUse guard (CLI + MCP)
    │   └── test-safety-check.sh    # Test suite for the safety guard
    ├── agents/
    │   ├── architect.md            # Citizen-developer project design (experimental)
    │   ├── bundle-dev.md           # Full development workflow
    │   ├── resource-import.md      # Import existing cloud resources
    │   └── upgrade-tester.md       # Day 2 upgrade testing
    ├── commands/
    │   ├── architect.md            # /massdriver:architect
    │   ├── develop.md              # /massdriver:develop
    │   ├── import.md               # /massdriver:import
    │   ├── test-upgrade.md         # /massdriver:test-upgrade
    │   └── gen.md                  # /massdriver:gen
    ├── hooks/
    │   └── hooks.json              # Safety guardrails (CLI + MCP tool calls)
    ├── templates/
    │   └── massdriver.local.md     # Settings template
    └── skills/
        ├── topology/
        │   └── SKILL.md            # Project and environment topology
        └── massdriver/
            ├── SKILL.md            # Core knowledge (mental model + workflows)
            ├── PATTERNS.md         # Bundle and resource type examples
            ├── snippets/           # Copy-paste templates
            └── references/
                ├── graphql.md      # GraphQL multi-entity queries
                ├── alarms.md       # AWS/GCP/Azure monitoring
                ├── compliance.md   # Checkov remediation
                ├── import.md       # Importing existing cloud resources
                ├── clouds.md       # AWS/GCP/Azure/Kubernetes providers, tags, deletion protection
                ├── deploy-order.md # Deploy order, batches, forks and previews
                ├── wiring.md       # Links, defaults, remote references, grants, credentials
                ├── teardown.md     # Teardown order and blockers
                └── stash.md        # Stash entries and widget keys
```

## Safety Guardrails

The plugin includes a deterministic safety hook (`scripts/massdriver-safety-check.sh`, no LLM in the loop) covering **both the CLI and the MCP tools**, which **hard blocks**:

- `mass bundle publish` without the `--development` (`-d`) flag
- `approve_deployment` — always, regardless of target. Approving proposed deployments (including rollbacks) is a human authorization step; agents can propose, humans approve in the UI.

With `protect_production` on (the default) it also blocks:

- Applying to, tearing down or deleting from a production environment, via CLI or MCP: `create_deployment` `PROVISION` / `DECOMMISSION`, `mass instance deploy` / `destroy`, environment deploy / decommission / delete, `orphan_instance`, and deleting production projects or instance resources. **Plans are exempt** — `PLAN` deployments and `mass instance deploy --plan` are dry-runs and allowed on any environment, including production.

With protection on, configuration changes against production — `update_instance`, instance secrets, remote references, environment defaults, `update_environment`, resource grants, `copy_instance` into production, and `propose_deployment` — **always ask for your approval**, even in auto mode. `mass config get --show-secrets` always asks, whatever the setting, since it reads your API key.

Set `protect_production: false` in `.claude/massdriver.local.md` and production follows your organization's Massdriver permissions, policies and approvals like any other environment.

Read-only MCP tools (`get_*`, `list_*`, `compare_*`, `evaluate_*`, `explain_*`) are auto-approved — no permission prompt, on any environment. `export_resource` still prompts since it returns unmasked secrets. Non-applying tools (`plan_deployment`, `rollback_deployment`, `reject_deployment`, `abort_deployment`) are allowed since they cannot change infrastructure without a human approval.

The production pattern is substring-matched against the **environment segment** of slugs only — a component *named* `prodcache` in a test environment is not blocked, while an environment named `preprod` is. Anything the hook has no opinion on falls through to Claude Code's normal permission prompt. The policy is tested: `scripts/test-safety-check.sh`.

## Configuration

Create `.claude/massdriver.local.md` in your project:

```yaml
---
mass_profile: default
protect_production: true
production_pattern: (prod|production)
organization_id: ""
default_test_project: ""
---
```

| Setting | Description |
|---------|-------------|
| `mass_profile` | Profile from `~/.config/massdriver/config.yaml`. **Steers the `mass` CLI only** — the MCP server's profile is fixed when Claude Code launches (see [MCP server setup](#mcp-server-setup)). Set both to the same profile, or the CLI and the control plane will target different organizations |
| `protect_production` | `true` (default): the hook blocks production deploys, teardown and deletes, and asks before production configuration changes. `false`: production follows your organization's Massdriver permissions, policies and approvals like any other environment |
| `production_pattern` | Regex to identify production environments when `protect_production` is `true` |
| `organization_id` | Default org ID (optional, used when running raw GraphQL queries; the MCP server gets its org from its own env/profile) |
| `default_test_project` | Where to create test environments (optional) |

See `massdriver/templates/massdriver.local.md` for full documentation.

## Examples

### Creating a PostgreSQL Bundle

```
/massdriver:develop PostgreSQL database bundle.
Presets: Development (t3.small, 20GB), Staging (t3.medium, 50GB), Production (r6g.large, 100GB, Multi-AZ).
PITR should be configurable, defaulting to enabled.
SSL enforcement is mandatory.
Needs a network connection and AWS credentials.
Produces a postgres resource with connection info.
```

### Creating a GCP Bucket Bundle

```
/massdriver:develop Cloud Storage bucket for user uploads on GCP.
Developers choose the storage class and an object retention period.
Uniform bucket-level access and encryption are non-negotiable.
Deletion protection is on by default.
Needs GCP credentials, produces a bucket resource.
```

### Creating an S3 Bundle

```
/massdriver:develop S3 bucket for static asset storage.
Developers choose versioning (on/off) and lifecycle policy (30/90/365 days).
Encryption at rest is non-negotiable.
Public access blocked by default but configurable.
Needs AWS credentials, produces an S3 bucket resource.
```

### Testing an Upgrade

```
/massdriver:test-upgrade api-prod-database 1.3.0
```

The agent will ask about your production naming convention, what to copy from prod (secrets, remote refs, env defaults), and whether to mirror or low-scale dependency components.

## Local Development & Testing (plugin contributors)

Test plugin changes straight from a working tree — no publish, no reinstall, nothing lands in `main`:

```bash
# 1. Work on a branch so main stays clean
git checkout -b my-change

# 2. Disable the marketplace-installed copy so it can't shadow your local one
claude plugin disable massdriver

# 3. Launch a session that loads the plugin from disk (this session only)
claude --plugin-dir /path/to/claude-plugins/massdriver
```

The MCP server registers from the local plugin too (Docker still required — see Installation).

Smoke test inside that session:
- `/mcp` — confirm the `massdriver` server is listed with its tools
- Run a command (e.g. `/massdriver:develop ...`) and confirm it routes to the right agent
- `/agents` — confirm the plugin's agents are registered
- Try `mass bundle publish` (no `-d`) — the safety hook should block it (`scripts/test-safety-check.sh` runs the full policy suite)

**Iterate:** `--plugin-dir` reads the live directory, so edit files → restart the session → retest. No republish cycle.

Validate manifests anytime:

```bash
claude plugin validate ./massdriver   # plugin.json
claude plugin validate .              # marketplace.json
```

When you're done: `claude plugin enable massdriver` to restore the installed copy. To ship: PR the branch into `main`, bump `version` in `massdriver/.claude-plugin/plugin.json`, merge; installed copies pick it up with `claude plugin update massdriver` (restart required).

## Requirements

- Docker (runs the [Massdriver MCP server](https://github.com/massdriver-cloud/mcp-server) — see Installation)
- [Massdriver CLI](https://docs.massdriver.cloud/cli/overview) (`mass`) — for bundle/resource-type publishing and local builds
- OpenTofu or Terraform
- A Massdriver account, with either an API key exported (`MASSDRIVER_API_KEY` + `MASSDRIVER_ORGANIZATION_ID`) or a profile in `~/.config/massdriver/config.yaml`

## Learn More

- [Massdriver Documentation](https://docs.massdriver.cloud/)
- [Bundle Development Guide](https://docs.massdriver.cloud/bundles/development)
- [Bootstrap Catalog](https://github.com/massdriver-cloud/massdriver-catalog) (sample bundles + resource types)

## License

Apache 2.0 - See [LICENSE](LICENSE)
