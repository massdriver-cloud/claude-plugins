---
name: massdriver
description: Develop and test Massdriver infrastructure bundles. Operates in four modes - FULL (interactive deploy loop via /massdriver:develop), UPGRADE TESTING (day 2 validation via /massdriver:test-upgrade), BUILD-ONLY (/massdriver:gen for local scaffolding), or IMPORT (adopting existing cloud resources via /massdriver:import). Auto-activates when working with massdriver.yaml, bundles/, resource-type/, platforms/, or projects/ directories. Use when creating bundles for any cloud, modifying IaC, testing deployments, planning deploy order, wiring resources across projects (grants, environment defaults, remote references), importing credentials or existing cloud resources, tearing environments down, writing stash widgets, validating upgrades, or fixing compliance findings.
---

# Massdriver Bundle Development

You are helping develop infrastructure bundles for Massdriver. This skill provides patterns, workflows, and reference material for bundle development against the platform.

**Tooling hierarchy — MCP first.** Every control-plane operation (projects, environments, components, instances, deployments, resources) is a tool on the `massdriver` MCP server — the server's tool list and schemas are the reference; don't guess arguments, read them. The `mass` CLI is used ONLY for filesystem-bound work the MCP server can't touch (see CLI Reference at the bottom), and for the stash (`mass alpha stash`), which has no MCP tools. The UI is only for first-time credential/secret bootstrapping and visual canvas inspection — hand the user a deep link with `get_url`. GraphQL is optional, for multi-entity queries only ([references/graphql.md](./references/graphql.md)).

## Mental Model (read first)

Massdriver separates **design time** from **deploy time**:

- **Project** — owns a **blueprint**: a graph of `components` connected by `links`. The blueprint is the architecture.
- **Component** — a slot in the blueprint backed by a bundle (the IaC). Add a component once at the project level — every environment gets it automatically.
- **Link** — a design-time wire from one component's output field to another component's input field. Becomes a connection at deploy time.
- **Environment** — a deployment context (e.g. `prod`, `staging`, `agentx7k2`). Environments materialize the blueprint into instances.
- **Instance** — a deployed component in a specific environment. Slug is `<project>-<env>-<component>` (e.g. `ecomm-prod-db`).
- **Resource** — the runtime output of an instance, conforming to a **resource type** (the schema contract). Bundles declare the resources they publish under `resources:` in `massdriver.yaml`.

Components are added exactly once, at the project level (`add_component`) — never per environment. Every environment automatically gets an instance for every component.

A dependency slot is filled by a **link** (another component on the same blueprint), an **environment default** (a resource made outside the blueprint, such as credentials or a platform project's network, one per type per environment), or a **remote reference** (one slot pointed at one specific resource). A resource used as an environment default or remote reference needs a **grant** that matches the consuming environment first, wherever it comes from. Deploy order follows these connections: a producer deploys before its consumers. See [references/deploy-order.md](./references/deploy-order.md) and [references/wiring.md](./references/wiring.md).

## Quick Start

| Workflow | Command | Use When |
|----------|---------|----------|
| **Full Development** | `/massdriver:develop <use-case>` | Creating/updating bundles with full test loop |
| **Upgrade Testing** | `/massdriver:test-upgrade <bundle>` | Validating version upgrades against prod config |
| **Quick Generation** | `/massdriver:gen <use-case>` | Scaffolding a bundle without deploy loop |
| **Resource Import** | `/massdriver:import <resource>` | Adopting existing cloud infra (new bundle, existing bundle, or resource-only) |

## Reference Files

- [PATTERNS.md](./PATTERNS.md) - Complete bundle and resource examples
- [references/graphql.md](./references/graphql.md) - GraphQL multi-entity queries
- [references/alarms.md](./references/alarms.md) - Adding monitoring alarms (AWS/GCP/Azure)
- [references/compliance.md](./references/compliance.md) - Post-deployment Checkov remediation
- [references/import.md](./references/import.md) - Importing existing cloud resources (new bundle / existing bundle / resource-only)
- [references/clouds.md](./references/clouds.md) - Provider blocks for AWS, GCP, Azure and Kubernetes, naming, tags, and protecting stateful resources
- [references/deploy-order.md](./references/deploy-order.md) - Deploy order from connections, small batches, development release blast radius, forks and previews
- [references/wiring.md](./references/wiring.md) - Links, environment defaults, remote references, grants, credentials, custom attributes
- [references/teardown.md](./references/teardown.md) - Taking environments and shared resources down in the right order
- [references/stash.md](./references/stash.md) - Stash entries and well-known widget keys
- [snippets/](./snippets/) - Copy-paste templates

## Safety Rules

1. **NEVER** run `mass bundle publish` without `--development` (`-d`) flag — and never dev-publish into a repository that still relies on republishing `0.0.0` without asking first; the first dev release locks `0.0.0` for good (see [Publishing Reference](#publishing-reference))
2. Production is guarded by default: the safety hook blocks provisioning, decommissioning and deleting production and asks the user before each production configuration change. When `protect_production: false` is set in `.claude/massdriver.local.md`, production follows the organization's Massdriver permissions, policies and approvals like any other environment. Plans are fine anywhere.
3. **ALWAYS** pass a `message` when creating deployments (`create_deployment`, `propose_deployment`)
4. **ALWAYS** publish after ANY code or definition change — the platform has no access to your local filesystem — changes don't exist until you publish
5. **ALWAYS** watch deployment logs after every deploy (`get_deployment_logs` with `follow: true`)
6. **ALWAYS** ask the user for help if you encounter auth/credential/tooling issues — do NOT probe or guess
7. **NEVER** call `approve_deployment` — approving proposed deployments (including rollbacks) is a human authorization step. The safety hook blocks it.
8. **NEVER** ask for a credential, key or token in chat, and never read or write one. Credentials are imported by the user in the UI (see [references/wiring.md](./references/wiring.md#credentials)).
9. **ALWAYS** check that the platform supports a plan before you build it: read the tool schema, the bundle (`get_bundle`) and the docs. Tell the user about any blocker first.
10. **NEVER** run more than three deployments at once. The provisioner can fail under bursts (see [references/deploy-order.md](./references/deploy-order.md)).

## Deprecated `massdriver.yaml` Fields

Do NOT include these fields (they cause linter warnings):
- `type` — Deprecated, remove entirely
- `access` — Deprecated, remove entirely

## Tool Boundaries

**MCP:** every control-plane operation is an MCP tool — the server's tool list and schemas are the reference; don't guess arguments, read them.

**CLI only (filesystem-bound — the MCP server cannot touch local files):**
- Bundle lifecycle: `mass bundle build|lint|new|publish|pull|import|template`
- Resource types: `mass resource-type publish|get|list`
- Local dev: `mass server`, `mass schema validate|dereference`, `mass whoami`

**Finding bundles and resource types:** to see what exists, regardless of published versions, `list_oci_repos` with `artifact_type: BUNDLE` or `RESOURCE_TYPE` (add `search` to narrow it). Each repo shows its `latestTag`; `get_oci_repo` lists every tag. Then `get_bundle` / `get_resource_type` for one that looks useful. `list_resources` finds *resources*, and its `resource_type` filter matches a specific version — pass `<type>@<version>`, or use `search`.

**UI Only:** first-time credential/secret bootstrapping and visual canvas inspection. Use `get_url` to hand the user a deep link.

**GraphQL:** nothing requires it. Use it only when one query spanning several entities beats a chain of tool calls. See [references/graphql.md](./references/graphql.md).

---

## Environment & Credentials Setup

**MANDATORY before any development work. Do not skip. Do not guess. Ask the user.**

### Credentials/Profile

- **MCP auth**: verify connectivity with `get_viewer` — it returns the authenticated identity. If it fails, stop, report the exact error, and ask the user to fix their MCP setup.
- **CLI auth**: run `mass whoami` and **compare it to `get_viewer`**. They are two independent credential paths and can silently disagree — the MCP server's profile is fixed at launch, while the CLI resolves a profile per command. If the organizations differ, STOP and tell the user: you would publish a bundle to one org and wire it up in another.
- **CLI profile** (needed for publish/build steps): ask which profile to use. The default profile needs no action. For an alternate profile, prefix each command — `MASSDRIVER_PROFILE=<name> mass bundle build`. Do **not** run `export MASSDRIVER_PROFILE=<name>` as its own step: each Bash call is a fresh shell and the export is gone by the next call.
- **Do not use the `--profile` flag.** It is a global flag; the safety hook reads the subcommand positionally, and while it now skips known global flags, the env-var prefix is the form the guards are built around. Prefer it.
- `MASS_PROFILE` is **not** a recognized variable. The CLI ignores it silently and runs against the default profile's org. Before any CLI delete, decommission or repository removal, confirm the org with `mass whoami`.
- Run locally, the `massdriver` Terraform provider authenticates from the CLI's default profile. Check which org that is before `tofu apply`.
- Changing the profile does **not** re-point the MCP server. If the user needs the control plane on a different organization, they must exit Claude Code, export `MASSDRIVER_PROFILE` (or `MASSDRIVER_API_KEY` + `MASSDRIVER_ORGANIZATION_ID`), and start a new session. There is no way to change it mid-session.

### Project & Environment

You'll likely need both a **project** and an **environment** before deploying anything:

- **Existing project + environment**: ask for the slugs and use them as-is. Instance slugs are `<project>-<env>-<component>`. Don't double-prefix.
- **Create new** (MCP): `create_project` (`id`, `name`), then `create_environment` (`project_id`, `id` = env suffix, `name`).
- **Clone a blueprint**: `clone_project` duplicates components + wiring into a new project (no environments copied).
- **Fork from prod**: `fork_environment` — copies the parent's component configuration into the new environment, with opt-in toggles for secrets, remote references, and environment defaults.

**Slug format reminders:**
- Project slug, env suffix, component id: max 20 chars, lowercase alphanumeric only.
- Instance slug = `<project>-<env>-<component>` (e.g. `ecomm-prod-db`).
- `create_environment` takes the project via `project_id` and just the env suffix as `id`; every other tool takes the FULL `<project>-<env>` environment identifier.
- Resource slug = `<project>-<env>-<component>.<resource-field>` (e.g. `ecomm-prod-db.database`).

### Error Recovery

If you encounter ANY auth, credential, CLI, or MCP connectivity issue: **stop and ask the user for help.** Do not probe environment variables, credential files, or try workarounds. Just tell them the error.

---

## Operational Modes

### Full Mode (Deploy Loop)
**Command:** `/massdriver:develop`
**Use when:** Testing bundles end-to-end, validating compliance, iterating on real infrastructure.

Workflow:
1. **Setup**: Verify MCP auth (`get_viewer`), cross-check CLI auth (`mass whoami` — same org?), ask for CLI profile, project, environment
2. **Requirements**: Gather design intent interactively
3. **Scaffold**: Generate bundle code
4. **Publish** (CLI): `mass bundle publish --development` (and `mass resource-type publish` for any new resource types)
5. **Add to blueprint** (MCP): `add_component` with `project_id`, `bundle_name`, `id`, `name` (once per project)
6. **Pin development channel** (MCP): `update_instance` with version `latest+dev` — the `+dev` suffix on the version constraint opts into development releases
7. **Deploy** (MCP): `create_deployment` (action `PROVISION`, params, message) then `get_deployment_logs` with `follow: true`
8. **Iterate**: Code → publish (CLI) → the deployed `+dev` instance deploys the new release by itself → follow that deployment's logs → fix → repeat
9. **Compliance**: Remediate Checkov findings
10. **Finalize**: Human marks stable when ready

### Upgrade Testing Mode
**Command:** `/massdriver:test-upgrade`
**Use when:** Validating bundle version upgrades before production rollout.

Workflow:
1. Fork production environment to a test env (`fork_environment` — copies component config; opt into secrets/refs/defaults)
2. Adjust any instances that shouldn't mirror prod exactly (`copy_instance` with `overrides`, e.g. low-scale dependencies)
3. Verify the mirror with `compare_environments`
4. Deploy current version as baseline (`create_deployment` + `get_deployment_logs follow:true`)
5. Pin target version (`update_instance`) → deploy upgrade
6. Validate success; audit what changed with `compare_deployments`
7. Report results (with `rollback_deployment` as the escape hatch if the upgrade regresses)
8. Tear down with `decommission_environment`, optionally `delete_environment` (see [references/teardown.md](./references/teardown.md))

### Build-Only Mode
**Command:** `/massdriver:gen`
**Use when:** Developing locally, scaffolding quickly, no cloud access needed.

Workflow:
1. Gather quick requirements
2. Generate bundle files
3. `mass bundle build && tofu validate`
4. Hand off to user

### Import Mode
**Command:** `/massdriver:import`
**Use when:** Adopting cloud resources that already exist — created by hand, by another IaC tool,
or in another account.

Three paths, chosen up front: author a **new bundle**, reuse an **existing bundle**, or
**register the resource only** as an imported resource with no IaC. The two bundle paths adopt
state with the imperative `tofu import` command against the instance's managed state — never
`import {}` blocks, which would hardcode one cloud resource ID into source shared by every
instance. Import runs locally; the plan runs in the provisioner via `create_deployment` with
`action: PLAN`. **Import never provisions any instance** — the resources already exist, and a
deploy before the plan is clean can destroy or duplicate them. For the same reason it pins exact
releases, never a `+dev` channel: a channel deploys on every publish. The channel advice
elsewhere in this skill is for bundle development only. See
[references/import.md](./references/import.md).

---

## Full Mode Workflow

### Phase 1: Requirements Gathering

Before writing code, gather these inputs through conversation:

**1. Use Case Description**
- What problem does this bundle solve?
- Who is the target user (developer, data scientist, ops)?
- What's the operational context (dev/staging/prod)?

**2. Resource Scoping**
Based on the use case, suggest appropriate cloud resources:
- Check existing bundles: `list_oci_repos` with `artifact_type: BUNDLE` (MCP)
- Check existing resource types: `list_oci_repos` with `artifact_type: RESOURCE_TYPE` (MCP)
- Propose resources that fit the lifecycle tier (foundational/stateful/compute)

**3. Preset Design**
Design `params.examples` presets for common configurations:
```yaml
params:
  examples:
    - __name: Development
      size: small
      storage_gb: 20
      high_availability: false
    - __name: Production
      size: large
      storage_gb: 100
      high_availability: true
```

**4. Compliance Strategy**
Understand compliance requirements:
- Which severity levels matter? (HIGH always, MEDIUM usually, LOW optional)
- Any checks to hardcode vs make user-configurable?
- Note: Full findings emerge during deployment - iterate as they appear

**5. Dependencies & Resources**
- What does this bundle need? What does it produce?
- Find available resource types with `list_oci_repos` (`artifact_type: RESOURCE_TYPE`), then `get_resource_type`
- **Resource types and Terraform providers are 1:1** — always base provider config on the credential resource type's schema
- Which cloud? Ask; do not assume. See [references/clouds.md](./references/clouds.md)
- Does it hold data? Then it gets a `deletion_protection` param, default on (see "Protect stateful resources" in [references/clouds.md](./references/clouds.md))

### Phase 2: Bundle Development

1. **Scaffold the bundle:**
   ```bash
   mkdir -p bundles/my-bundle/src
   # or use the template generator:
   mass bundle new -n my-bundle -t opentofu
   ```

2. **Check/create resource types:**
   - Find existing resource types: `list_oci_repos` with `artifact_type: RESOURCE_TYPE`
   - If the bundle needs a new resource type, create `resource-type/<name>/massdriver.yaml` (or `platforms/<name>/massdriver.yaml` for credential types — purely organizational)
   - **Publish a development release** while iterating:
     ```bash
     mass resource-type publish --development resource-type/<name>/massdriver.yaml
     ```
   - A development resource type release is used only by bundles whose `resource_type` opts in with an exact version or a `+dev` range (`<type>@~1+dev`). Stable ranges skip it.
   - A stable resource type release (no `--development`) cannot be overwritten. Get user approval first, and avoid breaking changes.

3. **Create massdriver.yaml** with `params`, `dependencies:` (inputs), `resources:` (outputs, published via `massdriver_resource`), and UI ordering. Existing bundles may still use `connections:`/`artifacts:` for these sections; `mass bundle lint` warns about them.

4. **Create Terraform code** — fetch the credential resource type FIRST:
   ```bash
   mass resource-type get <platform-name>  # e.g. aws-iam-role, gcp-service-account, azure-service-principal
   ```
   Then write the provider block using ONLY fields from that schema.

5. **Build and validate locally:**
   ```bash
   cd bundles/my-bundle
   mass bundle build
   cd src && tofu init && tofu validate
   ```

6. **PUBLISH** — the platform cannot read your local files:
   ```bash
   mass bundle publish --development
   ```

### Phase 3: Add to Project Blueprint

Components live at the **project** level. Once added, every environment auto-gets an instance. Use MCP:

- `add_component` — one-time per (project, bundle) pair
- `link_components` — wire one component's output field to another's input field (component IDs are `<project>-<comp>`)

Links validate against the bundle's **latest stable release**, even when the instance is pinned to a dev release. A dependency field added only in a dev release can't be linked yet (`'X' does not have an input field named 'Y'`) — it needs a stable release, which only the user can publish.

The component `id` is the final segment of every instance slug — keep it short (max 20 chars, lowercase alphanumeric).

### Phase 4: Deploy Loop

**Initial deploy in a target environment:**

1. **Pin the development channel** (MCP) so the instance picks up `--development` publishes: `update_instance` with version `latest+dev`. Release channels ride the version constraint — `latest+dev` / `~1+dev` accept development releases; `latest` / `~1` are stable-only.
2. **Deploy** (MCP): `create_deployment` (action `PROVISION`) with your preset params and a descriptive message
3. **Watch logs** (MCP): `get_deployment_logs` with `follow: true` — blocks until the deployment reaches a terminal status and returns the final status plus complete logs. Long deploys can outlast the default wait; raise `timeout_seconds` and re-call if still running.

**Iteration Loop:**

1. Make code changes, then ALWAYS publish (CLI): `mass bundle publish --development`
2. The publish deploys the new release to every deployed instance on a matching `+dev` channel. Do not start a second deployment of the same instance. Find the new one with `list_deployments` (`instance_id`, newest first) and follow it with `get_deployment_logs`. If other people's instances also sit on `+dev`, they deploy too: check first ([references/deploy-order.md](./references/deploy-order.md#development-releases-deploy-themselves)).
3. To change config, deploy yourself (MCP), three flavors:
   - **Reuse last config**: `create_deployment` with `action: PROVISION`, `use_latest_params: true` and a `message`
   - **Surgical edit**: `get_instance` to read the current `params`, modify the specific fields, then `create_deployment` with the full updated params
   - **Replace config**: `create_deployment` with the complete new `params` object
4. Check Checkov findings in the `get_deployment_logs` output (look for `Check:` / `FAILED` lines)

**Key ergonomic wins to remember:**
- `create_deployment` with `use_latest_params: true` reuses the instance's saved config. `params` is never a partial override: pass the full set or `use_latest_params`.
- `get_deployment_logs follow:true` rolls deploy-watching into one call — no polling loop.
- `compare_deployments` shows exactly what a deploy changed (bundle version + leaf-level param diff).
- `plan_deployment` re-runs a dry-run PLAN from any existing deployment's params without touching anything.

### Phase 5: Compliance Remediation

As Checkov findings emerge from deployment logs:

1. **Extract findings** from logs
2. **Triage by severity** (HIGH/MEDIUM/LOW)
3. **Apply strategy**: hardcode, make configurable, halt_on_failure, or skip
4. **Publish**: `mass bundle publish --development` (CLI). The `+dev` instance deploys the fix by itself; follow that deployment with `get_deployment_logs` (MCP)
5. **Repeat** until clean

See [references/compliance.md](./references/compliance.md) for detailed remediation guidance.

### Phase 6: Finalization

**CRITICAL: Never publish stable without explicit human authorization.**

When the bundle is compliance-clean and tested:
1. Update README.md with changelog entry
2. Bump version in massdriver.yaml
3. Wait for human to authorize: `mass bundle publish` (no `--development`)

---

## Build-Only Mode Workflow

For local development without deployments:

```bash
# 1. Create/edit bundle files
cd bundles/my-bundle

# 2. Generate src/_massdriver_variables.tf
mass bundle build

# 3. Validate IaC
cd src && tofu init && tofu validate

# 4. Optionally lint
cd .. && mass bundle lint

# 5. Optionally run the local dev server for interactive exploration
mass server -p 8080 --browser

# 6. When ready for deployment, switch to Full Mode
```

---

## Core Concepts

**Bundle**: Reusable IaC module with declarative configuration (`massdriver.yaml` + `src/` code). Published to an OCI repository.

**Resource Type**: Schema contract defining data passed between bundles. Lives in `resource-type/<name>/massdriver.yaml`. Supports:
- **Schema** → Generates UI form for manual resource creation
- **Instructions** (`instructions/`) → Markdown walkthroughs for obtaining values
- **Exports** (`exports/`) → Downloadable files (e.g., kubeconfig)
- **Environment Defaults** (`ui.environmentDefaultGroup`) → Auto-assign to instances
- **Connection Orientation** (`ui.connectionOrientation`) → How connections appear in UI

**Platform**: A resource type for cloud credentials. Lives in `platforms/<name>/massdriver.yaml`. Identical structure to other resource types — separate directory for organization only.

**Resource**: An instance of a resource type containing actual data (credentials, connection strings). Created by bundles via the `massdriver_resource` Terraform resource, or by users (UI form / `create_resource` MCP tool).

**Connection**: How instances receive resources at deploy time. Declared under `dependencies:` in `massdriver.yaml`, wired in the project blueprint via `link_components`, materialized as a connection in each environment, flows to Terraform as a variable at deploy. Overridable per instance with `set_remote_reference` (bind a slot to a resource from another project or an imported resource).

**Environment Default**: One resource per resource type for a whole environment, set with `set_environment_default`. For resources made outside the blueprint: credentials, a platform project's network or cluster. Needs a resource grant that matches the environment.

**Grant**: Shares a resource with environments that match its conditions (`create_resource_grant`). Required before any resource can be an environment default or remote reference. Links need none.

**Stash**: Small key/value entries on projects, environments, instances and deployments. `md/v1/*` keys show as widgets. See [references/stash.md](./references/stash.md).

**Component**: A slot in a project's blueprint backed by a bundle. Added once via `add_component`. Every environment auto-instantiates every component.

**Instance**: A deployed component in a specific environment. Slug is `<project>-<env>-<component>`. Configured + deployed via `create_deployment`.

**Key Flow**: Edit `massdriver.yaml` → `mass bundle build` → `tofu validate` → `mass bundle publish --development` (CLI) → `create_deployment` + `get_deployment_logs follow:true` (MCP)

---

## Bundle Design Philosophy

### Use-Case Oriented Bundles

Design bundles around developer use cases, not raw cloud APIs:

**Bad**: `aws-s3-bucket` (exposes every S3 option)
**Good**: `asset-storage` (for static assets), `data-lake-landing` (for data ingestion)

### The 80/20 Rule

A good bundle covers 80% of use cases. If a developer needs something outside that, they fork it. Resist over-generalization.

### Intentional Omission

Good bundles don't just encode defaults — they intentionally omit capabilities that don't belong:
- Asset storage shouldn't expose Glacier archival
- Logging buckets shouldn't expose public access
- Dev databases shouldn't offer Multi-AZ

### Developer-Focused Interface

Ask application questions, not infrastructure questions:
- **Bad**: "What instance class?" / "How many IOPS?"
- **Good**: "How much traffic do you expect?" / "What availability level?"

Presets (`params.examples`) anchor common choices in familiar language.

---

## Bundle Scoping and Resource Lifecycle

### The Lifecycle Principle

1. **"If I delete this bundle, what should disappear?"** → All those resources belong together
2. **"Who owns this operationally?"** → Different owners = separate bundles
3. **"How often does this change?"** → Different change frequencies = separate bundles

### Lifecycle Tiers

**Foundational** (rarely changes): Networks, registries, DNS zones
**Stateful** (medium lifecycle): Databases, caches, queues
**Compute** (frequent changes): Applications, functions, jobs

### Scoping Decision Tree

```
Is this resource...
├─ Shared by multiple things? ────────────> Connection
├─ Created before and lives after? ───────> Connection
├─ Owned by a different team? ────────────> Connection
├─ Changes on very different schedule? ───> Connection
└─ Specific to and dies with primary? ────> Same bundle
```

---

## Schema Validation

Massdriver validates `massdriver.yaml` against:
- Bundles: https://api.massdriver.cloud/json-schemas/bundle.json
- Resource Types: https://api.massdriver.cloud/json-schemas/resource-type.json

---

## Critical Rules

### 1. NEVER Edit Generated Files
`mass bundle build` writes `_massdriver_variables.tf` into each step's directory: one Terraform variable per param and dependency, plus `md_metadata`. Changes are overwritten on the next build.

### 2. Namespace Collision Warning
Params and dependencies share Terraform variable namespace:
```yaml
# BAD - Both create var.network
params:
  properties:
    network:
dependencies:
  network:
```

### 3. `resource_type` Is a Name Plus a Version Constraint
```yaml
dependencies:
  network:
    resource_type: network@~1  # Name as `mass resource-type list` shows it, constrained to its current major
    required: true
```
Never leave the version off — that means `latest`, and a breaking resource type release breaks the
bundle. Exact versions are fragile. See "Resource Type Versions" in [PATTERNS.md](./PATTERNS.md).

### 4. resources.tf Must Match massdriver.yaml
```yaml
# massdriver.yaml
resources:
  database:  # <-- field name
    resource_type: postgres@~2
    required: true
```
```hcl
# src/resources.tf
resource "massdriver_resource" "database" {
  field = "database"  # Must match
}
```

### 5. Always Include massdriver Provider
```hcl
terraform {
  required_providers {
    massdriver = {
      source  = "massdriver-cloud/massdriver"
      version = "~> 2.0"
    }
  }
}
```

### 6. SaaS Provisioner Constraints (HARD)
The platform's provisioner cannot run arbitrary local code. In bundle IaC:
- **No `null_resource`** / `terraform_data` with provisioners
- **No `data "external"`**
- **No shelling out** to `python3` or any other binary

Use provider-native attributes instead. Example: SES SMTP passwords come from
`aws_iam_access_key.<name>.ses_smtp_password_v4` — not a derivation script.

### 7. Resource Types and Providers Are 1:1
Always `mass resource-type get <platform-name>` before writing a provider block. The provider must use ONLY the fields from the credential resource type's schema.

### 8. Replace-Forcing Params Are Immutable
If changing an argument makes the provider destroy and recreate the resource (`ForceNew` in the provider's schema; "forces replacement" in a plan), every param that feeds it gets `$md.immutable: true`. Otherwise a routine edit in the UI becomes a delete.

### 9. Prefer Independent Resources Over Inline Blocks
When a provider can express a child object either as a nested block on its parent or as its own resource, use the independent resource and never both for the same object — the two fight over it and the plan never settles. Independent resources can be added, removed and imported one at a time.

### 10. Stateful Resources Protect Themselves
A plan is a check, not a lock. A bundle that holds data (database, bucket, volume, queue with retention) exposes a `deletion_protection` param, default on, wired to the cloud's own deletion protection. See [references/clouds.md](./references/clouds.md#protect-stateful-resources-in-the-bundle).

---

## File Responsibilities

| File | Purpose | Editable? |
|------|---------|-----------|
| `massdriver.yaml` | Source of truth - params, dependencies, resources, UI | Yes |
| `README.md` | Bundle documentation (displayed in UI) | Yes |
| `src/main.tf` | IaC code | Yes |
| `src/resources.tf` | massdriver_resource resources | Yes |
| `src/.checkov.yml` | Checkov skip rules | Yes |
| `operator.md` | Runbook with mustache templating | Yes |
| `src/_massdriver_variables.tf` | Generated variables | **Never** |

---

## Operator Runbook (`operator.md`) Rules

The runbook renders in the product with mustache templating (`id`, `params`,
`dependencies.<name>`, `resources.<name>`). It is engineer-facing operational documentation.

1. **No meta content.** Never document the templating context, list which fields can be
   interpolated, or include a "current configuration" snapshot table — the product has a config
   panel next to the runbook. The runbook is procedures, not a mirror of the form.
2. **Write for engineers.** No explainer or marketing headings ("At a glance",
   "Active alarms — what they mean"). Section titles name the operation or failure mode:
   "Rotate credentials", "Connection timeouts". Every section is symptom → diagnosis → fix
   with runnable commands.
3. **Guard interpolated values.** Resource/dependency data doesn't exist until after a
   successful deploy. Wrap resource-sourced sections in `{{#resources.<name>}}...{{/resources.<name>}}`
   (and dependency-sourced ones in `{{#dependencies.<name>}}`) so the runbook renders clean
   pre-deploy instead of showing empty values.
4. **Interpolate into commands.** `psql -h {{dependencies.database.auth.hostname}}` beats
   "find the hostname in the console."

See [snippets/operator-md.md](./snippets/operator-md.md) for the reference shape.

---

## Common Patterns

### Provider Blocks Use Credential Resources

The provider block reads only the fields of the credential's resource type. AWS, GCP, Azure, Kubernetes and deployment identity token (OIDC) examples are in [references/clouds.md](./references/clouds.md).

### Accessing Dependency Data

```hcl
var.network.id
var.database.auth.hostname
[for s in var.network.subnets : s.id if s.type == "private"]
```

### Publishing Resources

```hcl
resource "massdriver_resource" "database" {
  field = "database"
  name  = "PostgreSQL ${var.md_metadata.name_prefix}"

  resource = jsonencode({
    id = aws_rds_cluster.main.id
    auth = {
      hostname = aws_rds_cluster.main.endpoint
      port     = 5432
      database = var.database_name
      username = var.username
      password = random_password.main.result
    }
  })
}
```

### Param Presets

```yaml
params:
  examples:
    - __name: Development
      size: small
      storage_gb: 20
    - __name: Production
      size: large
      storage_gb: 100
  properties:
    size:
      type: string
      enum: [small, medium, large]
    storage_gb:
      type: integer
```

### Dynamic Dropdowns from Connection Data

```yaml
params:
  properties:
    database_policy:
      type: string
      $md.enum:
        connection: database
        options: .policies
        value: .name
```

### Optional Dependencies

```yaml
dependencies:
  network:
    resource_type: network@~1
    required: true
  bucket:
    resource_type: bucket@~0
    required: false  # var.bucket defaults to null
```

```hcl
locals {
  has_bucket = var.bucket != null
}
```

---

## Checkov Security Configuration

**Sequence: get deploys green first, then work compliance findings.** Don't block a failing
deploy on Checkov remediation.

Skips live ONLY in `src/.checkov.yml` — inline `# checkov:skip=` comments are ignored by the
platform:

```yaml
skip-check:
  # Aurora-only check, not applicable to standard RDS instances
  - CKV_AWS_162
  # Security group egress required for AWS API connectivity
  - CKV_AWS_382
```

Configure behavior in massdriver.yaml:
```yaml
steps:
  - path: src
    provisioner: opentofu
    config:
      checkov:
        halt_on_failure: '(.params.md_metadata.default_tags | .["md-environment"] // .["md-target"] // (.["md-instance"] | split("-")[1])) == "prod"'
```

Which keys `default_tags` holds depends on the organization's default tag settings, so the expression falls back across them. Replace `"prod"` with the organization's production environment name.

### Skip-Check Rules (STRICT)

A skipped check is skipped EVERYWHERE — `halt_on_failure` does NOTHING for skipped checks.

**ONLY skip checks that are genuinely irrelevant across ALL environments including production.**

**Valid reasons to skip:**
- Check is not applicable to the resource type (e.g., Aurora-only checks on standard RDS)
- Check targets infrastructure that is by design (e.g., SG egress for AWS service connectivity, public IPs on public subnets)
- Check requires infrastructure outside the bundle's scope (e.g., Lambda rotator for secret rotation)

**NEVER skip a check for something configurable via params** (e.g., multi-AZ, deletion protection, enhanced monitoring, TLS, automatic failover). If a user can toggle it, let checkov flag it naturally. `halt_on_failure` enforces compliance in production while giving users freedom in non-prod. Skipping a param-driven check requires explicit human direction — never do it on your own judgment.

**Invalid reasons to skip:**
- "Dev preset has it disabled for cost savings" — NO, the bundle runs in prod too
- "halt_on_failure enforces this in production" — NO, skipped checks are invisible to halt_on_failure
- "This bundle targets dev environments" — NO, all bundles eventually run in production

**Comments in `.checkov.yml`** must be factual about WHY the check is irrelevant. Never reference environments, presets, dev/prod distinctions, or halt_on_failure as justification.

**When in doubt, DO NOT skip.** Let the check fail, and let `halt_on_failure` do its job.

---

## Validation Checklist

Before publishing:
- [ ] `mass bundle build` succeeds
- [ ] `mass bundle lint` is clean (or run `mass bundle publish --development --fail-warnings`)
- [ ] No param/dependency name conflicts
- [ ] Every `resources:` entry has a matching `massdriver_resource` resource
- [ ] `tofu init && tofu validate` passes
- [ ] Resource JSON matches the resource type's schema
- [ ] Required providers include `massdriver-cloud/massdriver`
- [ ] Provider block based on `mass resource-type get <platform>` output (not guessed)

---

## Common Mistakes & Fixes

| Mistake | Fix |
|---------|-----|
| Coupled lifecycles (VPC in database bundle) | Use dependencies for foundational resources |
| Provider auth fails | `mass resource-type get <platform>` first, use ALL fields, `try()` for optional |
| "variable not declared" | Run `mass bundle build` |
| Param/dependency name collision | Rename one |
| resources.tf field mismatch | Ensure `field = "X"` matches `resources.X` |
| Publishing stable during development | Use `--development` until production-ready, unless the repository republishes `0.0.0` |
| Forgot to publish after code change | Platform can't read local files — always publish |
| Instance not picking up new release after publish | Bundle development: pin the development channel, `update_instance` with version `latest+dev`. An exact version is a pin (lock icon in the UI) and follows no channel. A never-deployed instance needs its first deploy by hand. Import: re-pin the exact release instead |
| Deployed again right after a dev publish | The publish already started a deployment on every deployed `+dev` instance. Follow that one |
| `create_deployment` with no `params` | Pass the full `params`, or `use_latest_params: true` |
| Environment default for a component on the same blueprint | Link it with `link_components`. Defaults are for resources made outside the blueprint |
| `set_environment_default` fails "not granted" | Create a resource grant that matches the environment first (`create_resource_grant`) |
| Decommission fails "resources are in use" | A consumer is still deployed or an environment default points at it. See [references/teardown.md](./references/teardown.md) |
| Asked the user to paste a credential | Send them to import it in the UI. See [references/wiring.md](./references/wiring.md#credentials) |
| Started many deployments at once | At most three at a time |
| Called a custom attribute built in | Say it is a custom attribute the organization defines, and check it exists |
| Application didn't pick up a runtime bundle change | Applications bundle their runtime at publish time. Republish every application on that runtime |
| `Repository is immutable. Tag '0.0.0' cannot be modified once other versions are published` | Another version (a `0.0.0-dev.*` counts) locked `0.0.0`. Bump the version, or delete and recreate the repository |
| Link retry fails: `a link already routes this field for an overlapping version range` | A failed or timed-out link attempt left a link behind. `mass component unlink <from>.<field> <to>.<field>`, then retry |
| Assumed a release-channel flag or enum | Channels ride the version constraint: `latest+dev` / `~1+dev` for development, `latest` / `~1` for stable |
| Tried `mass pkg create` / `mass component add` for deploys | `add_component` (MCP) once at the project level |
| Tried `mass pkg cfg` to set params | Params travel with each `create_deployment` call |
| Used `mass logs` or CLI deploy commands | `create_deployment` + `get_deployment_logs` (`follow: true`) via MCP |
| Deployed via CLI when MCP is available | Control-plane ops go through MCP tools; CLI is for filesystem work only |
| Called `approve_deployment` | Approval is human-only — the safety hook blocks it. Ask the user to approve in the UI |
| Inline checkov:skip comments | Use `src/.checkov.yml` file instead |
| Guessing provider config | Always `mass resource-type get` first — providers and resource types are 1:1 |
| Deploy without watching logs | Always follow with `get_deployment_logs` (`follow: true`) |
| Deployment without message | Always pass `message` to `create_deployment` |

---

## Publishing Reference

| What Changed | Command | Notes |
|--------------|---------|-------|
| Bundle code | `mass bundle publish --development` | `--development` (or `-d`), except into a repository that republishes `0.0.0` |
| Resource type | `mass resource-type publish --development resource-type/<name>/massdriver.yaml` | Used only by bundles that opt in with an exact version or `+dev` range. A stable publish needs user approval |
| Platform definition | `mass resource-type publish --development platforms/<name>/massdriver.yaml` | Same as resource types |

**After ANY change, you MUST publish.** The platform has no access to your local filesystem — changes don't exist until you publish.

Each bundle and resource type publishes to its own OCI repository (`create_oci_repo`, `artifact_type: BUNDLE` or `RESOURCE_TYPE`); publishing fails until it exists. A resource type also needs `version:` in its `massdriver.yaml`. Bundles and resource types share one repository namespace — a bundle can't take a name a resource type already has, or the reverse — so check `list_oci_repos` before settling on either name.

**`0.0.0` is mutable only while it's the repository's only version.** Publishing any other version, including the `0.0.0-dev.*` releases `--development` produces, locks `0.0.0` permanently, and versions can't be deleted. If a repository's workflow republishes `0.0.0` in place (common for catalogs and CI), don't dev-publish into it: test another way or ask the user first.

Applications bundle their runtime at publish time. After changing a runtime bundle, republish every application that runs on it; at non-`0.0.0` versions that's a version bump per runtime change.

After publishing a new bundle release, every instance on a matching channel moves to it, and each one that is deployed deploys it right away: `+dev` channels for development releases, `latest` / `~1` for stable ones. Instances that were never deployed or are decommissioned move to the release but do not deploy. To deploy one of those, call `create_deployment` with `action: PROVISION`, `use_latest_params: true` (or full `params` for a first deploy), and a message.

### Deleting a Bundle Repository

Deletion is refused while the repository is in use (`1 manifest, N deployed instances, M deployments`). Before starting, confirm the org (`mass whoami`) and check every environment the component lives in (`mass environment list <project>`, then each instance's status) — the component may be deployed in environments you didn't create. Then, in order:

1. Decommission every deployed instance of it.
2. Remove the component from every project blueprint (`mass component remove`; this removes it from every environment).
3. `mass repository delete <name>`.

The next publish starts fresh at `0.0.0`. CI that runs `mass repository create … || true` recreates the repository on its own.

---

## CLI Reference

```bash
# Resource types
mass resource-type list
mass resource-type get <name>            # ALWAYS do before writing providers

# Build / Lint / Local
mass bundle build                        # Generate _massdriver_variables.tf per step
mass bundle lint                         # Check massdriver.yaml for errors
mass bundle new -n my-bundle -t opentofu # Scaffold from a template
mass bundle pull <name>                  # Pull a published bundle to disk
mass server                              # Local bundle dev server
mass schema validate|dereference         # Schema tooling
tofu init && tofu validate               # Validate IaC

# Publish (NEVER stable without explicit human authorization)
mass bundle publish --development
mass resource-type publish --development resource-type/my-type/massdriver.yaml
mass resource-type publish --development platforms/my-cloud/massdriver.yaml

# Stash (no MCP tools; alpha)
mass alpha stash get|set|list|delete <scope>.<key>

# Auth / introspection
mass whoami
mass version

# Control plane, when the MCP server is unavailable
mass instance version <slug>@<version>   # Exact version = pinned; a constraint (latest+dev, ~1) follows a channel
mass instance deploy <slug> -m "<msg>"   # Can return before slow deploys (CloudFront) finish
mass instance get <slug> -o json | jq -r .status
mass component unlink <from>.<field> <to>.<field>
mass component remove <project>-<component>
mass repository delete <name>
```

After a CLI deploy or destroy, poll `.status` until it reaches the state you expect (`PROVISIONED` or `DECOMMISSIONED`) or `FAILED`. Right after a decommission starts, status still reads `PROVISIONED`, so wait for `DECOMMISSIONED` rather than for "not running".

---

## See Also

- [PATTERNS.md](./PATTERNS.md) - Complete examples
- [references/graphql.md](./references/graphql.md) - GraphQL multi-entity queries
- [references/alarms.md](./references/alarms.md) - Monitoring alarms
- [references/compliance.md](./references/compliance.md) - Checkov remediation
- [references/import.md](./references/import.md) - Importing existing cloud resources
- [references/clouds.md](./references/clouds.md) - Cloud provider patterns and stateful protection
- [references/deploy-order.md](./references/deploy-order.md) - Deploy order and safe iteration
- [references/wiring.md](./references/wiring.md) - Links, defaults, remote references, grants, credentials
- [references/teardown.md](./references/teardown.md) - Teardown
- [references/stash.md](./references/stash.md) - Stash and widgets
- [snippets/](./snippets/) - Copy-paste templates
