---
name: topology
description: Choose the topology of Massdriver projects. Use when the user asks which bundles go in which project, what the environments of a project stand for, or how projects share networks, clusters, databases and other resources. Covers stages, regions, standby, blue/green, per-customer environments, pool and dedicated, cells, sites, pull request previews, workspaces, purpose forks, platform layers, migrations, multi-cloud and regulated boundaries. Creates the projects and environments after the user approves, if the user has access. Not for turning one application idea into a deployed app (use the architect agent) or for writing and testing bundles (use the massdriver skill).
---

# Topology

A topology is the shape of the projects and environments of an organization.

- Reference: <https://docs.massdriver.cloud/continuous-delivery/topologies>
- Survey with the same questions: <https://docs.massdriver.cloud/continuous-delivery/topologies/choose>

## Rules

1. **A project is one blueprint.** All environments of a project have the same components and the same links. If two environments need different components, they are in different projects.
2. **An environment has one instance of each component.** Params and secrets are set per instance. Environments of one project can differ in size, region and credentials, but not in architecture. An instance does not have to be deployed.
3. **A slot is filled from one of three sources, in this order:**
   1. A **remote reference** on one slot of one instance. It points to a specific resource in another environment of the same project or of a different project.
   2. A **link** on the blueprint. It fills the slot from the linked component in the same environment.
   3. An **environment default** for the resource type. It fills each slot of that type that is still empty.
4. **A shared resource needs a resource grant** that covers the consuming environment.
5. **A fork is a new environment of the same project.** It copies the params of its parent. It copies environment defaults, secrets and remote references only when you ask for them.

The main test for each bundle: **what is one copy of it for?** The organization, a region and account tier, a network, a stage, a customer, a cell or a site. Bundles with the same answer can share a project. Bundles with different answers go in different projects.

## Procedure

Do these steps for each project. If the user describes several projects, do the steps for each one and then give the summary table.

1. Get the project name and the bundles it will contain. Use the bundles of the organization: get them with `list_oci_repos` with `artifact_type` set to `BUNDLE`. If the bundles are not known yet, ask what the project deploys.
2. Ask the questions in [Questions](#questions). Ask only the questions that apply. Ask a maximum of four questions in one message. If the conversation or the repository already gives an answer, do not ask it again. Tell the user which answer you used.
3. Find the result with [Decisions](#decisions).
4. Give the result in the format in [Result](#result).
5. Do not create or change anything in Massdriver until the user approves the topology. Then refer to [Apply](#apply).

## Questions

| # | Question | Ask when | Answers |
|---|---|---|---|
| Q1 | What does this project deploy? | Always | Things the company has one of · Networks · Clusters · Shared services · Edge · A service or product · Data platform · A copy per customer |
| Q2 | What does one production environment stand for? | Q1 = a service or product | A stage · A stage, and a region in production · A region · A cell · A physical site |
| Q2 | How are customers placed? | Q1 = a copy per customer | Every customer alone · Pool, and dedicated for a tier · Cells |
| Q3 | How does production survive a failure or a release? | Q1 = a service or product, and Q2 is not a cell or a site | Deploys in place · A standby in another region · Blue/green |
| Q4 | Where do the network and cluster come from? | Q1 = a service or product, a copy per customer, or data platform | Another Massdriver project · This blueprint · Terraform outside Massdriver |
| Q5 | Which short-lived environments does it need? (any) | Q1 = a service or product, a copy per customer, or data platform | Pull request previews · Developer or agent workspaces · Hotfix, load test, demo or training · None |
| Q6 | Does the blueprint hold data that a preview cannot copy? | Q5 includes pull request previews | Yes · No |
| Q7 | Does any of this apply? (any) | Always | Replacing an older architecture · The same app on another cloud · Some environments in a regulated boundary · Another team owns part of it · A customer tier needs extra components · None |

## Decisions

### Canvas (Q1)

| Q1 answer | Canvas | One copy per | Environments | How others use it |
|---|---|---|---|---|
| Things the company has one of | Organization | Organization | One, such as `global` | Remote reference. The container registry is an environment default in each application environment. |
| Networks | Network | Region and account tier | `nonuseast`, `produseast`, `prodeuwest`. Dev and staging share the non-production network. A transit hub is a separate project. | Environment default |
| Clusters | Compute Platform | Network | The same as the network when each network has one cluster. More when a network holds several clusters. | Environment default. Add-ons are linked to the cluster on this canvas. |
| Shared services | Shared Services | Account tier, or region and tier | One per account tier, or one per region and tier | Environment default when an environment has one of the type. Remote reference when a consumer must pick one, such as a shared database. |
| Edge | Edge | Stage | One per stage. One production edge for all regions. | Nothing uses it. It holds remote references to the application environments behind it. |
| A service or product | Application | Stage, and region in production | From Q2 and Q3 | Links on the canvas. Network, cluster and credentials are environment defaults. |
| Data platform | Data Platform | Stage | `dev` and `prod` | Pipelines read application databases by remote reference. |
| A copy per customer | Tenant Stack | Customer or cell | From Q2 | Each tenant environment has a remote reference to the control plane. The control plane is an application project. |

### Environment topology (Q2, Q3)

| Answer | Topology | Environments |
|---|---|---|
| Organization canvas | Singleton | `global` |
| Network or Compute Platform canvas | Regions | One per region and account tier |
| Edge or Data Platform canvas | Stages | One per stage |
| A stage | Stages | `dev`, `staging`, `prod` |
| A stage, and a region in production | Stages + Regions | `dev`, `staging`, `produseast`, `prodeuwest` |
| A region | Regions | One per region. All are production. |
| A cell | Cells | `cell1` to `cellN`. A router in another project has a remote reference to each cell. |
| A physical site | Sites | One per site. Each site sets its own cluster and credentials as environment defaults. |
| Every customer alone | Customers | One per customer |
| Pool, and dedicated for a tier | Pool and Dedicated | `pool` and one per dedicated customer |
| A standby in another region | + Standby | `primary` and `standby`. Nothing in the standby uses resources in the primary's region. |
| Blue/green | + Blue/Green | `blue` and `green` with the stateless components only |

### Other projects

| Condition | Result |
|---|---|
| Network or Compute Platform canvas | **Platform Layer.** Its resources are environment defaults in application environments. Several application environments can use one platform environment. |
| Q4 = another Massdriver project | **Platform Layer.** Set the network and cluster as environment defaults. They are not on this blueprint. |
| Q4 = Terraform outside Massdriver | **Imported platform.** Import the network and cluster as resources (`massdriver_imported_resource`), grant them, and set them as environment defaults. Refer to <https://docs.massdriver.cloud/onboarding/brownfield>. |
| Application or Tenant Stack canvas | **Singleton.** The container registry comes from the organization project as an environment default. |
| Tenant Stack canvas | **Control plane.** An application project with one environment per stage. |
| Blue/green | **Database project.** The database is not on this blueprint. It is in a project with one environment per stage. Both colors fill the database slot with a remote reference. |
| Standby, blue/green, or Edge canvas | **Edge.** The traffic switch is in the edge project. It has a remote reference to each production environment. |
| Q7 = replacing an older architecture | **Migration Pair.** Two projects. Shared state stays in the old project until it moves. The new project uses it by remote reference. |
| Q7 = the same app on another cloud | **Multi-Cloud.** One project per cloud. The application bundle can be the same if its dependencies are resource types that each cloud produces. |
| Q7 = a regulated boundary | **Isolated Boundary.** The same project if only credentials and region change. A different project if the boundary needs different components. Defaults and references inside the boundary point only to resources inside it. |

### Short-lived environments (Q5)

| Answer | Topology | How |
|---|---|---|
| Pull request previews | Pull Request Preview | `mass environment preview pr<N> -f preview.yaml` from staging, with `copyEnvironmentDefaults: true`. The preview is decommissioned when the pull request closes. |
| Developer or agent workspaces | Workspace | Fork dev. Deploy only the components that change. Point their slots to the parent's resources with remote references. |
| Hotfix, load test, demo or training | Purpose Fork | Fork the environment that the job needs. A load test gets its own cluster as an environment default. Decommission the fork after the job. |

### Fix first

Tell the user to fix these before they create the project:

| Condition | Fix |
|---|---|
| Q4 = this blueprint | Move the network and cluster to Network and Compute Platform projects. Set them as environment defaults. A network is needed once per region and account tier. An application is needed once per stage. |
| Q6 = yes | Move the data store to its own project. Fill its slots with remote references. A canvas that is forked for previews must not hold data that a fork cannot copy. |
| Q7 = another team owns part of it | Move that team's components to their own project. Access and release timing follow the project. |
| Q7 = a customer tier needs extra components | Put that tier in a separate project. Environments of one project differ only in params. |
| Two bundles on one canvas have different answers to "one copy per" | Split the canvas. |

## Result

For each project, give:

```
Project: <name>
Canvas: <canvas> (one copy per <answer>)
Environments: <topology> — <environment names>
Components: <id> (<bundle>), ...
Links: <from component>.<field> -> <to component>.<field>, ...
Short-lived: <topologies, or none>
Gets from other projects: <environment defaults and remote references, with the source project>
Fix first: <items, or none>
```

Link each topology to its section in the docs:

- Canvases: `https://docs.massdriver.cloud/continuous-delivery/topologies/canvas-design#<organization|network|compute-platform|shared-services|edge|application|data-platform|tenant-stack>`
- Environments: `https://docs.massdriver.cloud/continuous-delivery/topologies/environments#<stages|regions|standby|blue-green|customers|pool-and-dedicated|cells|sites>`
- Short-lived: `https://docs.massdriver.cloud/continuous-delivery/topologies/short-lived#<pull-request-preview|workspace|purpose-fork>`
- Other projects: `https://docs.massdriver.cloud/continuous-delivery/topologies/projects#<singleton|platform-layer|migration-pair|multi-cloud|isolated-boundary>`

For more than one project, also give a summary table:

| Project | Canvas | Environments | Short-lived | Gets from |
|---|---|---|---|---|

## Apply

Do this only after the user approves the topology. Use the `massdriver` MCP server. Read each tool's schema before you call it.

### Before you make changes

1. Call `get_viewer`. Tell the user the identity and organization that the changes will use.
2. Find what exists: `list_projects`, then `get_project` and `list_environments` for each project in the result. Do not create a project, component, link or environment that exists. If an existing project has components or links that are not in the result, tell the user. Do not remove them.
3. Find the shared resources: `list_resources` and `list_resource_grants`. A grant, environment default or remote reference needs a resource that exists. A resource exists after the environment that provides it is deployed, or after it is imported. If a resource does not exist yet, put its grant, default and reference in the list of follow-ups, after the deployment of the environment that provides it.
4. Check `protect_production` in `.claude/massdriver.local.md`. If it is `false`, the [safety guard](#safety-guard) does not apply: production environments follow the user's access like any other. Otherwise (the default), find the production pattern. It is `production_pattern` in `.claude/massdriver.local.md`. If that is not set, it is `(prod|production)`. The pattern is a regular expression that matches any part of an ID, so the default matches `prod`, `produseast`, `prodeuwest`, `preprod` and `nonprod`.
5. Tell the user each change you will make, in order, and the follow-ups. If `protect_production` is on, mark each change with the result of the [safety guard](#safety-guard): done by a person, or asks for approval. The user can approve all of the changes or only some.

Do not deploy. Do not import resources: an imported platform is imported by the Terraform that manages it (refer to <https://docs.massdriver.cloud/onboarding/brownfield>).

### Access

The service account or user of the MCP server must have access for each change. If a call fails because access is denied, stop. Tell the user which change failed and what it needed. Do not try a different tool or the CLI to make the same change. Give the user the remaining changes as a list, so that a person with access can make them.

### Safety guard

When `protect_production` is on, the plugin's safety guard checks each MCP call against the production pattern:

| Call | Guard | What to do |
|---|---|---|
| `create_environment` with an `id` that matches the pattern | Denies the call | Do not call it. A person creates the environment in the Massdriver UI. Put it in the list of remaining changes, with the changes that need it. Do not use `fork_environment` or the CLI to make the environment. |
| `set_environment_default` where the environment part of `environment_id` matches | Asks the user for approval | Call it. Tell the user before the call that it asks. |
| `set_remote_reference` where the environment part of `instance_id` matches | Asks the user for approval | Call it. Tell the user before the call that it asks. |
| `create_resource_grant` where `resource_id` is `<instance>.<field>` and the environment part of the instance matches | Asks the user for approval | Call it. Tell the user before the call that it asks. A grant on an imported resource (a UUID) does not ask. |

If the user does not approve a call, stop, and put that change and the changes after it in the list of remaining changes.

### Changes

Use the bundles of the organization. Get them with `list_oci_repos` with `artifact_type` set to `BUNDLE`. Get the link fields from `get_bundle`: `resources` of the source bundle and `dependencies` of the destination bundle, with the same resource type. If the organization does not have a bundle for a component, tell the user and do not add that component.

1. Create the projects in this order: organization, network, compute platform, shared services, then application, data platform, tenant stack and edge. A project that gives resources to other projects comes first.
2. For each project, `create_project`, then `add_component` for each component in the result, then `link_components` for each link in the result. Add a component one time for each project, not for each environment.
3. `create_environment` for each environment in the result. With `protect_production` on, skip each ID that matches the production pattern: a person creates those environments in the Massdriver UI. Their defaults and references wait until they exist.
4. For each resource that exists and that another project uses, `create_resource_grant` with the action `resource:export`. Set `recipient_conditions` to the attributes of the consuming environments. If the grant has no conditions, every environment can use the resource: tell the user before you do this.
5. In each consuming environment, `set_environment_default` for the network, cluster, credentials and registry. Use `set_remote_reference` for each slot that must point to one specific resource, such as a shared database.
6. Do not create short-lived environments now. For pull request previews, give the user the `mass environment preview` command and the `preview.yaml` for CI. For workspaces and purpose forks, give the user the `fork_environment` arguments: the parent and the copy options.
7. Give the user a link to each project with `get_url`, and the list of follow-ups.
