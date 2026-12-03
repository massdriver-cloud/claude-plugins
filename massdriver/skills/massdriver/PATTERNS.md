# Massdriver Pattern Reference

Complete examples for bundles, resource types, and platforms. Use these for copy-paste and learning.

> **Naming note:**
> - Schema contracts are **resource types**, and they live in `resource-type/<name>/massdriver.yaml`.
> - The Terraform provider's HCL resource is `massdriver_resource`.
> - The bundle YAML section keys are `params:`, `dependencies:` (inputs), and `resources:` (outputs).
> - Published resources are managed at runtime with the MCP tools `get_resource` / `export_resource` / `create_resource`.

## Resource Type Versions

Every `resource_type` in `dependencies:` and `resources:` takes `<name>@<version>`. The version
decides which resource versions a dependency accepts and which version a resource produces:

| `resource_type` | Accepts / produces | |
|---|---|---|
| `aws-iam-role@~1` | any `1.x.x` | **Default.** Constrain to the major version. |
| `aws-iam-role@~1.2` | any `1.2.x` | When the bundle needs something added in a minor release. |
| `aws-iam-role@1.2.3` | exactly `1.2.3` | Fragile — a `1.2.4` patch is neither accepted as an input nor produced as an output. |
| `aws-iam-role` | `latest` | **Never.** A resource type release with a breaking change breaks the bundle. |

A major-version constraint is safe as long as resource type releases follow semver: breaking
changes bump the major. Get the current version from `mass resource-type get <name>` and
constrain to its major. Version `0.0.0` is a special case: while it's the repository's only version
it can be republished in place, so a type at `0.0.0` changes without new versions. Constrain it
with `@~0`. Publishing any other version locks `0.0.0` for good.

## Complete Bundle Examples

### Infrastructure Bundle (Database Pattern)

This pattern shows a database bundle that:
- Requires a network connection
- Produces a database resource with auth credentials and access policies
- Uses immutable version field
- Protects its data with a `deletion_protection` param (see "Protect stateful resources" in [references/clouds.md](./references/clouds.md))

It targets AWS. The same shape works on GCP (Cloud SQL) or Azure (Flexible Server): change the provider, the resources, and the deletion protection setting.

**massdriver.yaml**:
```yaml
schema: draft-07
name: postgres
description: "PostgreSQL database with connection pooling"
source_url: https://github.com/YOUR_ORG/massdriver-catalog/tree/main/bundles/postgres
version: 0.1.0

params:
  required:
    - db_version
    - database_name
    - username
  properties:
    db_version:
      type: string
      title: PostgreSQL Version
      description: PostgreSQL major version
      default: "16"
      $md.immutable: true
      enum:
        - "14"
        - "15"
        - "16"
    database_name:
      type: string
      title: Database Name
      description: Name of the default database
      default: "mydb"
      pattern: ^[a-z][a-z0-9_]*$
    username:
      type: string
      title: Database Username
      default: "postgres"
      pattern: ^[a-z][a-z0-9_]*$
    deletion_protection:
      type: boolean
      title: Deletion Protection
      description: Refuse to delete the database. Turn off before you decommission.
      default: true

dependencies:
  network:
    resource_type: network@~1
    required: true

resources:
  database:
    resource_type: postgres@~2
    required: true

steps:
  - path: src
    provisioner: opentofu:1.10

ui:
  ui:order:
    - db_version
    - database_name
    - username
    - deletion_protection
    - "*"
```

**src/main.tf**:
```hcl
terraform {
  required_version = ">= 1.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.0"
    }
    massdriver = {
      source  = "massdriver-cloud/massdriver"
      version = "~> 2.0"
    }
  }
}

locals {
  name = "${var.md_metadata.name_prefix}-postgres"
}

resource "random_password" "main" {
  length  = 32
  special = false
}

resource "aws_db_subnet_group" "main" {
  name       = local.name
  subnet_ids = [for s in var.network.subnets : s.id if s.type == "private"]
  tags       = var.md_metadata.default_tags
}

resource "aws_db_instance" "main" {
  identifier     = local.name
  engine         = "postgres"
  engine_version = var.db_version

  db_name  = var.database_name
  username = var.username
  password = random_password.main.result

  instance_class      = "db.t3.micro"
  allocated_storage   = 20
  db_subnet_group_name = aws_db_subnet_group.main.name

  deletion_protection       = var.deletion_protection
  skip_final_snapshot       = !var.deletion_protection
  final_snapshot_identifier = var.deletion_protection ? "${local.name}-final" : null
  tags                      = var.md_metadata.default_tags
}
```

**src/resources.tf**:
```hcl
resource "massdriver_resource" "database" {
  field = "database"
  name  = "PostgreSQL ${var.md_metadata.name_prefix}"

  resource = jsonencode({
    id = aws_db_instance.main.id
    auth = {
      hostname = aws_db_instance.main.endpoint
      port     = 5432
      database = var.database_name
      username = var.username
      password = random_password.main.result
    }
    policies = [
      { id = "read-only", name = "Read Only" },
      { id = "read-write", name = "Read/Write" },
      { id = "admin", name = "Admin" }
    ]
  })
}
```

---

### Application Bundle (Multiple Connections Pattern)

This pattern shows an application that:
- Requires network and database connections
- Has an optional bucket connection
- Uses `$md.enum` for dynamic policy selection

**massdriver.yaml**:
```yaml
schema: draft-07
name: application
description: "Containerized application deployment"
source_url: https://github.com/YOUR_ORG/massdriver-catalog/tree/main/bundles/application
version: 0.1.0

params:
  required:
    - image
    - replicas
  examples:
    - __name: Development
      image: "nginx:latest"
      replicas: 1
    - __name: Production
      image: "nginx:stable"
      replicas: 3
  properties:
    image:
      type: string
      title: Container Image
      default: "nginx:latest"
    replicas:
      type: integer
      title: Replicas
      default: 2
      minimum: 1
      maximum: 10
    database_policy:
      type: string
      title: Database Access Policy
      $md.enum:
        connection: database
        options: .policies
        value: .name

dependencies:
  network:
    resource_type: network@~1
    required: true
  database:
    resource_type: postgres@~2
    required: true
  bucket:
    resource_type: bucket@~0
    required: false  # var.bucket defaults to null

resources:
  application:
    resource_type: application@~0
    required: true

steps:
  - path: src
    provisioner: opentofu:1.10

ui:
  ui:order:
    - image
    - replicas
    - database_policy
    - "*"
```

**src/main.tf** (handling optional dependencies):
```hcl
terraform {
  required_version = ">= 1.0"
  required_providers {
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.0"
    }
    massdriver = {
      source  = "massdriver-cloud/massdriver"
      version = "~> 2.0"
    }
  }
}

locals {
  name         = var.md_metadata.name_prefix
  has_bucket   = var.bucket != null
}

resource "kubernetes_deployment" "main" {
  metadata {
    name   = local.name
    labels = var.md_metadata.default_tags
  }

  spec {
    replicas = var.replicas

    selector {
      match_labels = { app = local.name }
    }

    template {
      metadata {
        labels = { app = local.name }
      }

      spec {
        container {
          image = var.image
          name  = "app"

          # Database connection (required)
          env {
            name  = "DATABASE_HOST"
            value = var.database.auth.hostname
          }

          # Bucket connection (optional)
          dynamic "env" {
            for_each = local.has_bucket ? [1] : []
            content {
              name  = "BUCKET_NAME"
              value = var.bucket.name
            }
          }
        }
      }
    }
  }
}
```

---

### Foundation Bundle (No Dependencies Pattern)

**massdriver.yaml**:
```yaml
schema: draft-07
name: network
description: "Virtual private cloud network"
source_url: https://github.com/YOUR_ORG/massdriver-catalog/tree/main/bundles/network
version: 0.1.0

params:
  required:
    - cidr
  properties:
    cidr:
      type: string
      title: Network CIDR
      default: "10.0.0.0/16"
      pattern: ^([0-9]{1,3}\.){3}[0-9]{1,3}\/[0-9]{1,2}$
    subnets:
      type: array
      title: Subnets
      default:
        - name: "public-a"
          cidr: "10.0.1.0/24"
          type: "public"
        - name: "private-a"
          cidr: "10.0.10.0/24"
          type: "private"
      items:
        type: object
        required: [name, cidr, type]
        properties:
          name:
            type: string
          cidr:
            type: string
          type:
            type: string
            enum: [public, private]

resources:
  network:
    resource_type: network@~1
    required: true

steps:
  - path: src
    provisioner: opentofu:1.10

ui:
  ui:order:
    - cidr
    - subnets
    - "*"
```

---

## Resource Type Patterns (a.k.a. Artifact Definitions)

Resource types live in `resource-type/<name>/massdriver.yaml`. They define schema contracts for data passed between bundles.

**Directory structure:**
```
resource-type/
└── my-artifact/
    ├── massdriver.yaml       # Required: schema + UI config
    ├── instructions/         # Optional: markdown walkthroughs
    │   └── Getting Started.md
    └── exports/              # Optional: downloadable files
        └── config.json
```

**Available fields:**
- `name` - Artifact identifier (required)
- `label` - Display name (required)
- `icon` - URL to icon image
- `schema` - JSON Schema for artifact data (required)
- `version` - Semantic version of the resource type. Always set it: without it the CLI warns and publishes `0.0.0`
- `ui.connectionOrientation` - `link` (the default; can be linked on the canvas) or `environmentDefault` (used only as an environment default)
- `ui.environmentDefaultGroup` - Group name for env defaults; `credentials` marks a cloud credential type
- `ui.instructions` - Array of instruction file references, shown when someone imports a resource of this type
- `exports` - Downloadable files rendered from the resource with Liquid templates

### Platform/Credential Artifact (Full Example)

**platforms/aws/massdriver.yaml** (or resource-type/aws-iam-role/massdriver.yaml):
```yaml
name: aws-iam-role
label: AWS IAM Role
version: 1.0.0
icon: https://example.com/aws-icon.png

ui:
  connectionOrientation: environmentDefault
  environmentDefaultGroup: credentials
  instructions:
    - label: AWS CLI
      path: ./instructions/AWS CLI.md
    - label: AWS Console
      path: ./instructions/AWS Console.md

exports: []

schema:
  title: AWS IAM Role
  description: AWS IAM role credentials for authentication and authorization.
  type: object
  required:
    - arn
  properties:
    arn:
      title: IAM Role ARN
      description: Amazon Resource Name (ARN) of the IAM role to assume.
      type: string
      pattern: ^arn:aws:[a-zA-Z0-9._-]*:[a-zA-Z0-9._-]*:(?:[0-9]{12})?:[a-zA-Z0-9/:._-]+$
      message:
        pattern: "Must be a valid AWS ARN."
      examples:
        - "arn:aws:iam::123456789012:role/MyRole"
    external_id:
      title: External ID
      description: Optional external ID for additional security when assuming the role.
      type: string
```

### Database Artifact (Credentials + Policies)

**resource-type/postgres/massdriver.yaml**:
```yaml
name: postgres
label: PostgreSQL
version: 2.0.0

schema:
  title: PostgreSQL Database
  description: PostgreSQL database with connection details and access policies
  type: object
  required:
    - auth
    - id
    - policies
  properties:
    auth:
      title: Authentication
      type: object
      required:
        - hostname
        - port
        - database
        - username
        - password
      properties:
        hostname:
          title: Host
          type: string
        port:
          title: Port
          type: integer
          default: 5432
        database:
          title: Database
          type: string
        username:
          title: Username
          type: string
        password:
          $md.sensitive: true
          $md.copyable: false
          title: Password
          type: string
    id:
      title: ID
      type: string
    policies:
      title: Access Policies
      type: array
      items:
        type: object
        required:
          - id
          - name
        properties:
          id:
            type: string
          name:
            type: string
```

### Network Artifact (Environment Default)

**resource-type/network/massdriver.yaml**:
```yaml
name: network
label: Network
version: 1.0.0

ui:
  environmentDefaultGroup: networks

schema:
  title: Network
  type: object
  required:
    - id
    - cidr
    - subnets
  properties:
    id:
      title: ID
      type: string
    cidr:
      title: CIDR
      type: string
    subnets:
      title: Subnets
      type: array
      items:
        type: object
        required:
          - id
          - cidr
        properties:
          id:
            type: string
          cidr:
            type: string
          type:
            type: string
            enum:
              - public
              - private
```

### Minimal Artifact

**resource-type/application/massdriver.yaml**:
```yaml
name: application
label: Application
version: 0.1.0

schema:
  title: Application
  type: object
  required:
    - deployment_id
    - name
  properties:
    deployment_id:
      title: Deployment ID
      type: string
    name:
      title: Name
      type: string
    tags:
      type: object
      additionalProperties:
        type: string
```

### Artifact with Exports (Downloadable Configs)

Exports let users download config files rendered from a resource with Liquid templates. Common use cases: kubeconfig, VPN certs, CLI configs.

**resource-type/kubernetes-cluster/massdriver.yaml**:
```yaml
name: kubernetes-cluster
label: Kubernetes Cluster
version: 1.0.0

ui:
  environmentDefaultGroup: clusters
  instructions:
    - label: kubectl Setup
      path: ./instructions/kubectl.md

exports:
  - downloadButtonText: Download Kubeconfig
    fileFormat: yaml
    templatePath: ./exports/kubeconfig.yaml.liquid
    templateLang: liquid

schema:
  title: Kubernetes Cluster
  type: object
  required:
    - cluster_endpoint
    - cluster_ca_certificate
    - cluster_token
  properties:
    cluster_endpoint:
      title: API Server Endpoint
      type: string
    cluster_ca_certificate:
      title: CA Certificate
      type: string
      $md.sensitive: true
    cluster_token:
      title: Service Account Token
      type: string
      $md.sensitive: true
    cluster_name:
      title: Cluster Name
      type: string
```

**resource-type/kubernetes-cluster/exports/kubeconfig.yaml.liquid**:
```liquid
{%- assign c = artifact.payload -%}
apiVersion: v1
kind: Config
clusters:
  - name: {{ c.cluster_name }}
    cluster:
      server: {{ c.cluster_endpoint }}
      certificate-authority-data: {{ c.cluster_ca_certificate }}
contexts:
  - name: {{ c.cluster_name }}
    context:
      cluster: {{ c.cluster_name }}
      user: {{ c.cluster_name }}-user
current-context: {{ c.cluster_name }}
users:
  - name: {{ c.cluster_name }}-user
    user:
      token: {{ c.cluster_token }}
```

A template reads the resource's payload as `artifact.payload` and its ID as `artifact.id`. It renders unmasked values, so downloading needs `resource:export`. A template path that does not exist fails the publish.

---

## Platform Definition Pattern

Platforms are resource types for cloud authentication. They're technically identical to other resource types in `resource-type/` — the separate `platforms/` directory is purely organizational to distinguish credential resource types from infrastructure ones.

**platforms/aws/massdriver.yaml**:
```yaml
name: aws-iam-role
label: AWS IAM Role
version: 1.0.0
icon: https://example.com/aws-icon.svg

ui:
  environmentDefaultGroup: credentials  # Can be set as environment default
  instructions:
    - label: AWS CLI
      path: ./instructions/AWS CLI.md
    - label: AWS Console
      path: ./instructions/AWS Console.md

exports: []  # Optional: downloadable files

schema:
  title: AWS IAM Role
  description: IAM role for Massdriver to assume when deploying resources
  type: object
  required: [arn, external_id]
  properties:
    arn:
      title: Role ARN
      description: ARN of the IAM role to assume
      type: string
      pattern: ^arn:aws:iam::[0-9]{12}:role/.+$
    external_id:
      $md.sensitive: true
      title: External ID
      description: External ID for secure role assumption
      type: string
```

**How bundles consume platform credentials:**

```yaml
# Bundle's massdriver.yaml - declares it needs AWS credentials
dependencies:
  aws_authentication:
    resource_type: aws-iam-role@~1
    required: true
```

```hcl
# Bundle's src/main.tf - uses credential to configure provider
provider "aws" {
  region = "us-east-1"
  assume_role {
    role_arn    = var.aws_authentication.arn
    external_id = var.aws_authentication.external_id
  }
}
```

GCP and Azure are the same shape with a `gcp-service-account` or `azure-service-principal` dependency. Their provider blocks, Kubernetes, and deployment identity tokens (OIDC) are in [references/clouds.md](./references/clouds.md).

**Environment Defaults Flow:**
1. A person imports the credential in the UI from the resource type's instructions. Agents never handle the secret values (see [references/wiring.md](./references/wiring.md#credentials))
2. A grant shares it with the environments that need it: `create_resource_grant`
3. It becomes each environment's default: `set_environment_default`
4. The blueprint includes a component for the database bundle (`add_component`)
5. Each environment instantiates the component, and each instance receives its environment's credential
6. The Terraform provider authenticates with it at deploy time

**Cross-Project Sharing:**
- Project A (platform team) deploys the network and grants its resource to the application environments (`create_resource_grant`)
- Project B (application team) sets that network as an environment default in each of its environments (`set_environment_default`)
- A remote reference (`set_remote_reference`) is for one slot that must point at one specific resource, such as a shared database
- See [references/wiring.md](./references/wiring.md)

---

## operator.md Pattern

```markdown
---
templating: mustache
---

# PostgreSQL Runbook

Operational procedures for `{{id}}`.

{{#resources.database}}
## Quick Connect

```bash
PGPASSWORD={{resources.database.auth.password}} psql \
  -h {{resources.database.auth.hostname}} \
  -U {{resources.database.auth.username}} \
  -d {{resources.database.auth.database}}
```
{{/resources.database}}

## Failure Modes

### Connection timeouts

1. Diagnosis: check security group / network path
2. Fix, then verify with Quick Connect above
```

Templating context: `id`, `params`, `dependencies.<name>`, `resources.<name>`. Follow the
Operator Runbook rules in SKILL.md: no config snapshot tables or templating meta in the runbook
itself, engineer-facing headings, and `{{#resources.<name>}}` / `{{#dependencies.<name>}}` guards
around interpolated values so the runbook renders clean before first deploy.

---

## Anti-Patterns to Avoid

### Namespace Collision
```yaml
# BAD - Both create var.database
params:
  properties:
    database:
dependencies:
  database:

# GOOD - Distinct names
params:
  properties:
    database_name:
dependencies:
  database:
```

### Mismatched Field Names
```yaml
# massdriver.yaml
resources:
  postgres_db:        # <-- field name
    resource_type: postgres@~2
    required: true
```
```hcl
# BAD
resource "massdriver_resource" "database" {
  field = "database"  # Should be "postgres_db"!
}
```

### Don't Include .json in resource_type
```yaml
# BAD
resource_type: network.json

# GOOD
resource_type: network@~1
```

### Never Edit Generated Files
- `src/_massdriver_variables.tf` (rewritten by every `mass bundle build`)
