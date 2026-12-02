# Stash and Widgets

The stash is alpha. Key names and schemas can change, so read the schema each time instead of
relying on the examples below.

Each project, environment, instance and deployment has a stash of small key/value entries. Keys
that start with `md/` are well-known: the UI draws them as widgets, such as a status dot on an
instance or a banner on an environment. Any other key is free-form. An entry with a `label` shows
as a row on the Metadata panels.

Docs: <https://docs.massdriver.cloud/guides/stash>

## Pick the key

| Key | Set on | Shows |
|---|---|---|
| `md/v1/health` | Instance | Status dot |
| `md/v1/usage` | Instance | Usage bar |
| `md/v1/traffic` | Instance | Traffic on the lines that leave the instance |
| `md/v1/urls` | Instance | Docs, API and App buttons |
| `md/v1/banner` | Environment | Banner across the environment |
| `md/v1/links` | Environment | Buttons in the environment header |
| `md/v1/changes/<step>` | Deployment | Plan results for one bundle step |

The full list, with each key's entity, format and JSON Schema, comes from the `alphaWidgetCatalog`
GraphQL query:

```graphql
query {
  alphaWidgetCatalog { name entity key keySegments segmentValues version format schema }
}
```

## Validate before you write

1. Get the key's entry from `alphaWidgetCatalog`.
2. Write the value on the entity kind the catalog names, in the catalog's `format`. Most `md/`
   keys are `JSON`, and a `JSON` value must be a JSON object.
3. Validate the value against the entry's `schema` with a JSON Schema validator before you write
   it. The server rejects an invalid `md/` write. Validating first catches the error before a
   script writes the same bad value to many instances.
4. Use the versioned key, `md/v1/health`, not `md/health`.

`md/v1/health` is a JSON object, not a plain string: `{"state": "<word>", "color": "<color>"}`.
`state` is required, up to 64 characters. `color` is optional: `green`, `amber`, `red`, `blue`,
`purple`, `gray`, or `#RRGGBB`. Without a color, `healthy`, `ok` and `up` are green; `degraded`,
`warning` and `recovering` are amber; `down`, `failed` and `error` are red; any other state is
gray.

## Write

The MCP server has no stash tools. Use the CLI, the Terraform provider, or the GraphQL mutation
`alphaSetStashEntry`.

**CLI** (`mass` 2.7.0 or later). The address is `<scope>.<key>`. The scope is a project
(`shop`), an environment (`shop-dev`), an instance (`shop-dev-api`) or a deployment UUID.

```bash
mass alpha stash set shop-dev-api.md/v1/health '{"state": "degraded"}' --format json --ttl 600
mass alpha stash get shop-dev-api.md/v1/health
mass alpha stash list shop-dev-api
```

**From a bundle** (Terraform provider `massdriver-cloud/massdriver` 2.8.1 or later). Inside a
deployment an empty `provider "massdriver" {}` block signs in with the deployment's token. Build
the instance ID from `md_metadata`. Which default tags exist depends on the organization's
settings, so fall back across them:

```hcl
locals {
  tags        = var.md_metadata.default_tags
  instance_id = try(local.tags["md-instance"], "${local.tags["md-project"]}-${local.tags["md-target"]}-${local.tags["md-manifest"]}")
}

resource "massdriver_stash_entry" "urls" {
  instance = local.instance_id
  key      = "md/v1/urls"
  format   = "JSON"
  value    = jsonencode({ app_url = "https://${local.hostname}" })
}
```

`local.hostname` stands for whatever the bundle exposes. `md/v1/urls` takes `docs_url`, `api_url`
and `app_url`, each an http or https URL, and needs at least one.

**From a provisioner step script**, use `$MASSDRIVER_INSTANCE_ID` and `$MASSDRIVER_DEPLOYMENT_ID`.
`mass alpha stash` signs in with the deployment's token.

## Rules

- A write replaces the whole entry: value, format, label, TTL and flags. Pass every setting each
  time.
- Give live signals (health, usage, traffic) a TTL, so the widget goes away when the writer stops.
  Do not manage a value that must expire with Terraform: Terraform writes it again on the next
  apply.
- Stashes do not inherit. A key on an environment is not visible in its instances' stashes.
- A deployment can read and write its own deployment, instance, environment and project stashes.
  It can read, but not write, the stashes of the instances it depends on.
- An `md/` key cannot be sensitive. Keep a secret that a later step needs under a free-form key
  with `--sensitive`.
- Limits: 64 KiB per value, 1000 keys per stash.
- People need `stash:view` to see entries and `stash:write` to change them. `project:view` does
  not include them.
- A write to a production environment's or instance's stash changes what people see in
  production. Ask the user first.
