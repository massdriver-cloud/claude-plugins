---
name: gen
description: Quickly generate a bundle scaffold without the full interactive deploy loop
argument-hint: <use-case description>
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
  - AskUserQuestion
---

# Quick Bundle Generation

Generate a Massdriver bundle scaffold based on a use case description. This is the non-interactive "quick gen" mode - it creates the bundle files and hands off to you for testing.

## What This Does

1. Ask a few quick questions about the bundle
2. Generate the complete bundle structure
3. Run local validation (`mass bundle build`, `tofu validate`)
4. Hand off to you for deployment and testing

## Usage

```
/massdriver:gen MySQL database for OLTP workloads on AWS

/massdriver:gen Cloud Run service with a custom domain on GCP

/massdriver:gen Storage account for a data lake landing zone on Azure

/massdriver:gen Helm chart for a Redis cache on an existing Kubernetes cluster
```

## Instructions

### 1. Quick Requirements

Ask the user (if not clear from the description):
- Cloud provider (AWS, GCP, Azure)?
- What connections does it need (network, credentials)?
- What resource does it produce?
- Does it hold data? (Then it gets a `deletion_protection` param, default on.)
- Any specific presets they want?

### 2. Generate Bundle Structure

Create the bundle in `bundles/<bundle-name>/`:

```
bundles/<bundle-name>/
├── massdriver.yaml     # Bundle manifest with params, dependencies, resources
├── README.md           # Bundle documentation
├── operator.md         # Runbook template
└── src/
    ├── main.tf         # Primary Terraform code
    ├── resources.tf    # massdriver_resource resources
    └── .checkov.yml    # Checkov skip rules (if any)
```

### 3. Apply Best Practices

- **Params**: Focus on 3-5 developer-facing questions, use presets
- **80/20 rule**: Cover common use cases, don't over-generalize
- **Dependencies**: Use existing resource types (`mass resource-type list`)
- **Runbook**: `operator.md` is engineer-facing — no templating-context meta or config snapshots
  (the product has a config panel), no explainer headings; actionable ops sections with runnable
  commands, resource-sourced values wrapped in `{{#resources.<name>}}` guards
- **Resources**: Match the resource type's schema exactly
- **Provider**: `mass resource-type get <platform>` FIRST, then write provider using only those fields — resource types and providers are 1:1. Patterns for each cloud: `references/clouds.md` in the massdriver skill
- **Compliance**: Default to secure settings, add `halt_on_failure` for prod

### 4. Local Validation

Run validation:
```bash
cd bundles/<bundle-name>
mass bundle build
mass bundle lint
cd src && tofu init && tofu validate
```

Fix any issues before finishing.

### 5. Hand Off

Tell the user:
- Where the bundle was created
- How to publish it: `mass bundle publish --development`
- For new resource types, publish them first: `mass resource-type publish --development resource-type/<name>/massdriver.yaml`, and have the bundle opt in with a `+dev` range until the stable release
- To deploy: add the bundle as a component once at the project level (MCP `add_component`), then per environment pin the development channel (MCP `update_instance`, version `latest+dev`) and deploy (MCP `create_deployment` + `get_deployment_logs follow:true`)
- Suggest using `/massdriver:develop` if they want the full test loop
