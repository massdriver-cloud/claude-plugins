# Cloud Patterns

Bundles for every cloud have the same shape: a credential dependency, a provider block built from
it, names from `name_prefix`, tags from `default_tags`, and resources published with
`massdriver_resource`. Only the provider and the resource names change. Ask which cloud the bundle
targets. Do not assume one.

## The credential is a dependency

- The bundle declares the credential as a dependency. It is usually filled by an environment
  default ([wiring.md](./wiring.md)).
- Read the credential's resource type first: `get_resource_type`, or
  `mass resource-type get <name>`. The provider block uses only fields in that schema. Type names
  and fields differ between organizations. The blocks below are examples, not a fixed list.
- Constrain the version to the type's current major, such as `<type>@~1`. For a `0.x` type,
  constrain to the minor, such as `<type>@~0.1`.

### AWS

```hcl
provider "aws" {
  region = var.region
  assume_role {
    role_arn    = var.aws_authentication.arn
    external_id = try(var.aws_authentication.external_id, null)
  }
  default_tags {
    tags = var.md_metadata.default_tags
  }
}
```

### GCP

```hcl
provider "google" {
  project        = var.gcp_authentication.project_id
  credentials    = jsonencode(var.gcp_authentication)
  region         = var.region
  default_labels = local.labels
}
```

GCP labels allow lowercase letters, digits, `_` and `-`, up to 63 characters. Clean the default
tags before you use them as labels:

```hcl
locals {
  labels = { for k, v in var.md_metadata.default_tags : lower(k) => substr(lower(replace(v, "/[^a-zA-Z0-9_-]/", "_")), 0, 63) }
}
```

### Azure

```hcl
provider "azurerm" {
  features {}
  client_id       = var.azure_service_principal.client_id
  client_secret   = var.azure_service_principal.client_secret
  subscription_id = var.azure_service_principal.subscription_id
  tenant_id       = var.azure_service_principal.tenant_id
}
```

`azurerm` has no default tags. Set `tags = var.md_metadata.default_tags` on each resource.

### Kubernetes and Helm

A cluster dependency carries the API server address and a way to sign in. For the official
`massdriver-kubernetes-cluster` type with token sign-in:

```hcl
provider "kubernetes" {
  host                   = var.kubernetes_cluster.cluster.server
  cluster_ca_certificate = base64decode(var.kubernetes_cluster.cluster["certificate-authority-data"])
  token                  = var.kubernetes_cluster.user.token
}
```

Prefer token or client certificate sign-in. An `exec` sign-in runs a command, such as
`aws eks get-token`, that may not exist in the provisioner. Kubernetes label values allow up to 63
characters.

### Deployment identity tokens (OIDC)

If the organization's credential types carry a `token_level` field, the bundle signs in with a
short-lived token file instead of a stored key:

| Cloud | Provider setting |
|---|---|
| AWS | `assume_role_with_web_identity { role_arn, session_name = var.md_metadata.name_prefix, web_identity_token_file = "/massdriver/oidc/${var.aws_authentication.token_level}.jwt" }` |
| GCP | `credentials = jsonencode({ type = "external_account", ... credential_source = { file = "/massdriver/oidc/<level>.jwt" } })` |
| Azure | `use_oidc = true`, `oidc_token_file_path = "/massdriver/oidc/<level>.jwt"` |

Full blocks: <https://docs.massdriver.cloud/platform-operations/security/deployment-identity-tokens>.

## Names, tags and the environment

- Name every cloud resource from `var.md_metadata.name_prefix`. Never ask the user for project or
  environment names.
- Apply `var.md_metadata.default_tags` to every resource that takes tags or labels.
- Which keys `default_tags` holds depends on the organization's settings. To branch on the
  environment, fall back across the keys that may be there:

  ```hcl
  locals {
    tags          = var.md_metadata.default_tags
    environment   = try(local.tags["md-environment"], local.tags["md-target"], split("-", local.tags["md-instance"])[1])
    is_production = contains(["prod", "production"], local.environment)
  }
  ```

  Match the names to the organization's production environments.

## Protect stateful resources in the bundle

A plan is a check. It does not stop an apply. The protection that holds when someone deploys or
decommissions has to be in the bundle itself.

- Give every bundle that holds data a `deletion_protection` param, default `true`, wired to the
  cloud's own setting:

  | Cloud | Setting |
  |---|---|
  | AWS | `deletion_protection` on RDS and Aurora, `deletion_protection_enabled` on DynamoDB, `force_destroy = false` on S3 |
  | GCP | `deletion_protection` and `settings.deletion_protection_enabled` on Cloud SQL, `deletion_protection` on GKE, `force_destroy = false` on Cloud Storage |
  | Azure | an `azurerm_management_lock` with `lock_level = "CanNotDelete"`, created when the param is on |
  | Kubernetes | `reclaimPolicy: Retain` on the storage class, `helm.sh/resource-policy: keep` on resources Helm must not delete |

- Take a final snapshot or backup on delete where the cloud supports one.
- `lifecycle { prevent_destroy = true }` takes only a literal, so it blocks every destroy of that
  resource, including test teardowns and replacements. Use it only for a resource the bundle must
  never delete. Otherwise use the cloud's setting behind the param.
- A param that forces a replacement gets `$md.immutable: true`.
- Do not skip a Checkov check about deletion protection or backups. The param makes it
  configurable, and `halt_on_failure` enforces it in production.
- A test environment needs the param off to decommission cleanly. Set it off in the test
  instance's params, not in the bundle's default.
