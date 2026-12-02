# Deploy Order

An instance deploys only when every required dependency is filled. Work out the order from the
bundles before you deploy anything. Do not guess it from component names.

## Design time and deploy time

- A component is added once per project, with `add_component`. Every environment of the project
  gets an instance of it. Adding a component deploys nothing.
- Deploying happens per instance, per environment. The order below is the order of those
  deployments.

## Read the order from the bundles

1. `get_project` for the components and the links of the blueprint.
2. For each component, `get_bundle` with its bundle name and version. `dependencies` are the
   inputs. `resources` are the outputs. Each entry names a resource type.
3. Draw an edge from A to B when A produces a resource that fills a dependency of B. A link is
   such an edge. A dependency that an environment default or a remote reference fills is also an
   edge: the resource behind it must exist before B deploys.
4. Sort the components so every producer comes before its consumers. Components with no edge
   between them can deploy in any order.
5. A dependency with `required: false` does not block a deploy. If B should still use it, deploy
   A first.

Inside one environment, `deploy_environment` uses this same order. Across projects nothing orders
the work for you: the environment that provides a shared resource deploys first, then its
resource is granted, then the consumers use it (see [wiring.md](./wiring.md)).

## Check before you deploy

- `list_environment_unfulfilled_dependencies` lists every required input that nothing fills. An
  empty list means the environment can deploy. Fill each entry with a link, an environment default
  or a remote reference.
- `list_environment_links` lists the blueprint links that apply in this environment. A link
  applies only where the versions at both ends fall inside its version range.
- If something the plan depends on is not in a tool's schema or the docs, say so to the user
  before you build. Do not build on a guess about how the platform behaves.

## Deploy in small batches

The provisioner can fail when many deployments start at the same moment.

- When you deploy instances yourself, keep at most three running at a time. Start the next one
  when one finishes (`get_deployment_logs` with `follow: true`).
- `deploy_environment` schedules every instance of the environment at once. Use it for a small
  environment. For a large one, deploy instance by instance in the order above.
- If a deployment fails during a burst with an error that is not in the IaC, such as a provisioner
  or queue error, deploy that one instance again on its own before you change any code.

## Development releases deploy themselves

`mass bundle publish --development` moves every instance on a matching `+dev` channel
(`latest+dev`, `~1+dev`) to the new release. Each of those instances that is deployed starts a
deployment right away. Instances that were never deployed, or are decommissioned, move to the
release but do not deploy.

Before you publish:

1. Find the instances on the channel. Open the bundle's repository page (`get_url` with type
   `repo_instances`, the bundle name as `id`, and a version), or query GraphQL:

   ```graphql
   query {
     instances(organizationId: "<org>", filter: { ociRepoName: { eq: "<bundle>" } }) {
       items { id version status }
     }
   }
   ```

2. If instances other than your test instances have a `+dev` version, tell the user how many will
   deploy, and ask first. They all deploy at once, which is also a burst.

After the publish, do not start a second deployment of the same instance. Find the one the publish
started (`list_deployments` with `instance_id`, newest first) and follow its logs. An instance's
first deployment is always started by hand: `create_deployment` with `action: PROVISION` and full
`params`.

## Where to try a change

- Never deploy to production to test a change. A plan (`action: PLAN`) is safe in any environment.
- Fork the environment you want to copy: `fork_environment`, or
  `mass environment fork <parent> <id> --copy-environment-defaults`. A fork copies params.
  It copies environment defaults, secrets and remote references only when you ask.
- A copied environment default works only if the resource's grant also matches the fork. A grant
  with the condition `md-environment=prod` does not match a fork called `agentx7k2`. Check
  `list_resource_grants` on each default before you rely on the copy.
- For pull requests, `mass environment preview pr<N> -f preview.yaml` forks, sets defaults,
  overrides instances and deploys, and is safe to run again on every push. Tear the preview down
  when the pull request closes ([teardown.md](./teardown.md)).

## GitHub Actions workflows

- Do not use `hashFiles()` in a job-level `if:`. GitHub rejects the workflow. Compute the value in
  a step and read the step's output, or put the condition on the step.
- Authenticate `mass` with a service account token in `MASSDRIVER_API_KEY` and
  `MASSDRIVER_ORGANIZATION_ID`, read from repository secrets. Never write a token into the
  workflow file.
