# Terrateam GCP OIDC setup

This bootstraps a workload identity pool for github actions and creates service accounts that the pool can access, with optional restrictions to repositories for all, or per service account.

The service accounts' permissions to modify GCP resources have to be granted elsewhere.

## Narrowing who can use the provider

By default the provider accepts a token from any workflow in any repository of `github_org`. Set `attribute_condition` to narrow it, for example to one workflow file:

```hcl
attribute_condition = <<-EOT
  assertion.repository == 'my-org/my-repo' &&
  assertion.workflow_ref.startsWith('my-org/my-repo/.github/workflows/terraform.yml@') &&
  assertion.event_name == 'workflow_dispatch'
EOT
```

The condition applies to every service account in the pool. Use `additional_attribute_mapping` to expose more token claims as attributes, for example `{ "attribute.workflow_ref" = "assertion.workflow_ref" }`.
