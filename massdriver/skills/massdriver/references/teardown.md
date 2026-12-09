# Teardown

Tear down in the reverse of the deploy order ([deploy-order.md](./deploy-order.md)): consumers
first, producers last. Across projects, tear down the application projects before the platform
projects whose resources they use.

Massdriver refuses to decommission an instance whose resources are still in use. The
decommission fails with "resources are in use" while:

- an instance that uses one of its resources is deployed, in this or any other environment, or
- an environment uses one of its resources as its environment default.

Grants do not block a decommission, but a grant on a resource that no longer exists is clutter.

## Before you start

1. Tell the user if the target is production. Decommissioning production follows the organization's Massdriver permissions; when `protect_production` is on (the default), the safety hook blocks it.
2. `get_viewer`, and tell the user the organization the teardown will use.
3. List what will go: `list_instances` with `environment_id`. Tell the user the list and the order,
   and get a yes before you start.

## Find who uses each resource

For each resource of each instance you will tear down, find its consumers outside the
environment. One GraphQL query per resource shows all of them:

```graphql
query {
  resource(organizationId: "<org>", id: "<project>-<env>-<component>.<field>") {
    environmentDefaults { items { id environment { id } } }
    remoteReferences { items { id field instance { id status } } }
    connections { items { toInstance { id status } } }
    grants { items { id recipientConditions } }
  }
}
```

Without GraphQL, check `get_environment` (its `defaults`) for each environment the resource's
grants match, and `get_instance` for instances that may use it.

## Steps

1. **Consumers in other environments or projects.** Decommission them first, or move them off
   the resource:
   - Environment default: `remove_environment_default` with the default's ID (from
     `get_environment`), then set another default if the environment still needs one.
   - Remote reference: decommission the consuming instance. The API documents that a remote
     reference cannot be removed from a deployed instance. After the decommission,
     `remove_remote_reference` clears it, and the slot falls back to its link or environment
     default.
2. **The environment.** `decommission_environment` tears down every instance in reverse dependency
   order. It returns before the work is done. Watch each instance's DECOMMISSION deployment
   (`list_deployments`, then `get_deployment_logs` with `follow: true`) rather than its status.
   To tear down a few instances, use `create_deployment` with `action: DECOMMISSION` and
   `use_latest_params: true`, one at a time, consumers first.
3. **Decommission protection.** If the environment has decommission protection on, the call is
   refused. Ask the user to turn it off. Do not turn it off yourself.
4. **Stateful resources.** A bundle with deletion protection on refuses to delete its database or
   bucket, and the decommission fails at apply. That is the protection working. Ask the user
   whether the data can go. If yes, they deploy the instance with protection off, then you
   decommission it. A resource with `prevent_destroy` in the code cannot be destroyed without a
   bundle change.
5. **Grants.** Delete grants (`delete_resource_grant`) that were made only for the instances you
   removed.
6. **The empty environment.** `delete_environment` when the user wants it gone. Leave it if they
   want to keep its description as a record.

## Beyond one environment

- `remove_component` takes the component off the blueprint of every environment of the project,
  including production. Do it only when the user asks, and only after its instances in every
  environment are decommissioned.
- An imported resource is deleted with `delete_resource`. Delete only imported resources that you
  or the user created for the work being torn down. A provisioned resource goes away with its
  instance.
