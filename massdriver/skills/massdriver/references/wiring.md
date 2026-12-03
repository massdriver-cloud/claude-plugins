# Wiring Resources

A dependency slot of an instance is filled from one of three sources. The first one that applies
wins:

1. **Remote reference.** One slot of one instance points at one resource: a resource from another
   environment or project, or an imported resource.
2. **Link.** A wire on the blueprint from one component's resource to another component's
   dependency, in the same project. Every environment gets it.
3. **Environment default.** One resource per resource type for the whole environment. It fills
   every slot of that type that is still empty.

## Which one to use

| The resource | Use |
|---|---|
| Comes from another component on the same blueprint | Link: `link_components` |
| Was made outside this project, and many components need it: cloud credentials, or a network, cluster or registry from a platform project | Environment default |
| One slot must point at one specific resource elsewhere, such as a shared database, or a parent environment's resource in a preview | Remote reference |

- Do not make a bundle output of the same blueprint an environment default. Link it.
- A remote reference cannot point at a resource that an instance in the same environment produced.
  Use a link for that.
- A resource type with `ui.connectionOrientation: environmentDefault` cannot be linked on the
  canvas. Credential types usually are this kind.

## Grant, then use

A resource can be an environment default or a remote reference only in environments that one of
its grants matches. This holds for every resource: one from another project, an imported one, and
one from another environment of the same project. Without a matching grant,
`set_environment_default` and `set_remote_reference` fail with "not granted to this
environment". Links need no grant.

1. **The resource must exist.** A provisioned resource exists after its instance deploys. An
   imported resource exists after someone imports it. If it does not exist yet, deploy the
   provider first ([deploy-order.md](./deploy-order.md)).
2. **Check the grants.** `list_resource_grants` on the resource.
3. **Create a grant if none matches.** `create_resource_grant` with `action: resource:export` and
   `recipient_conditions`. CLI: `mass resource grant create <resource> --condition <key>=<value>`.

   | Share with | Condition |
   |---|---|
   | Every environment of project `shop` | `{"md-project": ["shop"]}` |
   | Every environment called `staging`, in any project | `{"md-environment": ["staging"]}` |
   | Environments with a custom attribute `stage` of `nonprod` | `{"stage": ["nonprod"]}` |

   More keys narrow the match. More values for one key widen it. Environments inherit their
   project's attributes. A grant with no conditions shares the resource with every environment in
   the organization: tell the user before you create one.
4. **Use it.**
   - Environment default: `set_environment_default` with `environment_id` and `resource_id`.
     CLI: `mass environment default <environment> <resource>`. One default per resource type per
     environment.
   - Remote reference: `set_remote_reference` with `instance_id`, `field` (the dependency's name in
     the bundle) and `resource_id`. CLI:
     `mass instance remote-reference set <instance> <field> <resource>`.
5. **Deploy the consumer.** Both take effect on the consuming instance's next deployment.

Set a remote reference before the consumer's first deployment. The API documents that an instance
must not be deployed (`PROVISIONED` or `FAILED`) when a remote reference is set or removed. If the
call is refused on a deployed instance, tell the user; changing it means decommissioning the
consumer first.

Resource IDs: a provisioned resource is `<project>-<env>-<component>.<field>`, such as
`net-staging-vpc.network`. An imported resource is a UUID.

Grants cannot be edited. To change one, delete it (`delete_resource_grant`) and create a new one.

## Credentials

Cloud credentials are imported resources of a credential resource type. The organization's
types decide which fields exist. Read the type with `get_resource_type` before you ask for
anything.

- Never ask the user to paste a credential, key or token into the chat. Never write one to a file,
  a command line or a log, and never read private key files.
- Send the user to import it in the UI, where the resource type's instructions explain how to make
  it: `https://app.massdriver.cloud/orgs/<org>/resources?importResource=<type>@latest`, such as
  `...?importResource=azure-service-principal@latest`. `importResource=true` opens the dialog
  without a type.
- When the user says it is imported, find it with `list_resources` (filter by `resource_type`),
  grant it to the environments that need it, and set it as their environment default.
- If the organization has credential types for deployment identity tokens (OIDC), prefer them.
  There is no long-lived key to store or rotate. See
  <https://docs.massdriver.cloud/platform-operations/security/deployment-identity-tokens>.

## Custom attributes

Keys such as `team`, `stage`, `tier`, or an opt-in flag that an automation reads (`autodeploy`,
`autorollback`) are custom attributes. They are not built in. An organization admin declares each
key first, with its scope (project, environment, component or repo) and its allowed values.

- When you mention one, say it is a custom attribute the organization defines.
- Check it exists before you use it, with `list_custom_attributes`. An undeclared key is
  rejected.
- Keys that start with `md-` are system attributes. Massdriver sets them and they cannot be set by
  hand: `md-project`, `md-environment`, `md-component`, `md-instance` and others.
- `update_project`, `update_environment` and `update_component` replace the whole attribute set
  when you pass `attributes`. Read the current set and include the keys you want to keep. The CLI
  flag `-a` does the same.
- Declaring a new custom attribute (`create_custom_attribute`) changes the whole organization. Ask
  the user first. `required: true` makes it mandatory for every new entity at that scope.
- An imported resource does not inherit `md-project` or `md-environment`. Conditions on those keys
  match environments, not the resource, so grants on imported resources still work.
