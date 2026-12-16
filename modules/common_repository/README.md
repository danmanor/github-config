# Common repository configuration

Create a repository with managed labels, permissions, and branch protection rules.

## Examples

### A very typical repository

```
module "repo_docs" {
  source      = "./modules/common_repository"
  name        = "docs"
  description = "General documentation for the AI in a Box project"
}
```

### A repository with a team collaborator

```
module "repo_docs" {
  source      = "./modules/common_repository"
  name        = "docs"
  description = "General documentation for the AI in a Box project"
  teams = [
    {
      team_id = "docs-workers"
      permission = "push"
    }
  ]
}
```
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.9.0 |
| <a name="requirement_github"></a> [github](#requirement\_github) | ~> 6.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_github"></a> [github](#provider\_github) | ~> 6.0 |

## Resources

| Name | Type |
|------|------|
| [github_branch_protection.repo_protection](https://registry.terraform.io/providers/integrations/github/latest/docs/resources/branch_protection) | resource |
| [github_issue_label.repo_labels](https://registry.terraform.io/providers/integrations/github/latest/docs/resources/issue_label) | resource |
| [github_repository.repo](https://registry.terraform.io/providers/integrations/github/latest/docs/resources/repository) | resource |
| [github_repository_collaborators.repo_collaborators](https://registry.terraform.io/providers/integrations/github/latest/docs/resources/repository_collaborators) | resource |
| [github_repository_environment.env](https://registry.terraform.io/providers/integrations/github/latest/docs/resources/repository_environment) | resource |
| [github_repository_ruleset.status_checks](https://registry.terraform.io/providers/integrations/github/latest/docs/resources/repository_ruleset) | resource |
| [github_repository_ruleset.tag_creation](https://registry.terraform.io/providers/integrations/github/latest/docs/resources/repository_ruleset) | resource |
| [github_repository_ruleset.tag_immutable](https://registry.terraform.io/providers/integrations/github/latest/docs/resources/repository_ruleset) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_all_members_permission"></a> [all\_members\_permission](#input\_all\_members\_permission) | Permission for all organization members | `string` | `"triage"` | no |
| <a name="input_allow_merge_commit"></a> [allow\_merge\_commit](#input\_allow\_merge\_commit) | Allow merge commits on pull requests | `bool` | `true` | no |
| <a name="input_allow_rebase_merge"></a> [allow\_rebase\_merge](#input\_allow\_rebase\_merge) | Allow rebase merging on pull requests | `bool` | `true` | no |
| <a name="input_allow_squash_merge"></a> [allow\_squash\_merge](#input\_allow\_squash\_merge) | Allow squash merging on pull requests | `bool` | `true` | no |
| <a name="input_allow_update_branch"></a> [allow\_update\_branch](#input\_allow\_update\_branch) | Always show the Update branch button on pull requests, even when the branch is not required to be up to date | `bool` | `false` | no |
| <a name="input_archived"></a> [archived](#input\_archived) | Whether the repository is archived | `bool` | `false` | no |
| <a name="input_branch_protection"></a> [branch\_protection](#input\_branch\_protection) | Configure branch protection if true | `bool` | `true` | no |
| <a name="input_contributor_teams"></a> [contributor\_teams](#input\_contributor\_teams) | Teams granted push access to this repository. An entry in "teams" for the same team overrides this permission. | `list(string)` | `[]` | no |
| <a name="input_description"></a> [description](#input\_description) | Repository description | `string` | n/a | yes |
| <a name="input_dismiss_stale_reviews"></a> [dismiss\_stale\_reviews](#input\_dismiss\_stale\_reviews) | Dismiss approving reviews when new commits are pushed. Only has an effect when required\_approvals is not null. | `bool` | `false` | no |
| <a name="input_environments"></a> [environments](#input\_environments) | GitHub environments to create for this repository | <pre>list(object({<br/>    name = string<br/>    reviewers = optional(object({<br/>      teams = optional(list(string), [])<br/>      users = optional(list(string), [])<br/>    }))<br/>    deployment_branch_policy = optional(object({<br/>      protected_branches     = optional(bool, true)<br/>      custom_branch_policies = optional(bool, false)<br/>    }))<br/>  }))</pre> | `[]` | no |
| <a name="input_is_template"></a> [is\_template](#input\_is\_template) | Set this to true if this is a template repository | `bool` | `false` | no |
| <a name="input_labels"></a> [labels](#input\_labels) | List of labels to configure on the repository | <pre>list(object({<br/>    name        = string<br/>    color       = string<br/>    description = string<br/>  }))</pre> | `null` | no |
| <a name="input_lock_branch"></a> [lock\_branch](#input\_lock\_branch) | Make the protected branch read-only, blocking all pushes. Intended for repositories that have been merged into another repo and are pending archival. | `bool` | `false` | no |
| <a name="input_merge_queue"></a> [merge\_queue](#input\_merge\_queue) | Merge queue configuration. When set, enables merge queue on the default branch and disables strict status checks (the queue handles freshness). | <pre>object({<br/>    merge_method                      = optional(string, "SQUASH")<br/>    max_entries_to_build              = optional(number, 5)<br/>    max_entries_to_merge              = optional(number, 5)<br/>    min_entries_to_merge              = optional(number, 1)<br/>    min_entries_to_merge_wait_minutes = optional(number, 5)<br/>    check_response_timeout_minutes    = optional(number, 60)<br/>    grouping_strategy                 = optional(string, "ALLGREEN")<br/>  })</pre> | `null` | no |
| <a name="input_name"></a> [name](#input\_name) | The name of the repository | `string` | n/a | yes |
| <a name="input_pages"></a> [pages](#input\_pages) | Configuration for github pages | <pre>object({<br/>    source = optional(object({<br/>      branch = string<br/>      path   = string<br/>    }))<br/>    build_type = optional(string, "legacy")<br/>    cname      = optional(string)<br/>  })</pre> | `null` | no |
| <a name="input_pull_request_bypassers"></a> [pull\_request\_bypassers](#input\_pull\_request\_bypassers) | Actors allowed to merge without the required pull request reviews (including code owner reviews). Only has an effect when required\_approvals is not null. Actor names must begin with '/' for users or 'org-name/' for teams. | `list(string)` | `[]` | no |
| <a name="input_push_allowances"></a> [push\_allowances](#input\_push\_allowances) | Actors allowed to push to the protected branch. When set, restricts both direct pushes and PR merges to these actors only. Actor names must begin with '/' for users or 'org-name/' for teams. | `list(string)` | `null` | no |
| <a name="input_require_code_owner_reviews"></a> [require\_code\_owner\_reviews](#input\_require\_code\_owner\_reviews) | Require an approving review from a code owner (per the repository's CODEOWNERS file) before merging a pull request. Only has an effect when required\_approvals is not null. | `bool` | `false` | no |
| <a name="input_required_approvals"></a> [required\_approvals](#input\_required\_approvals) | Number of approvals required before merging a pull request | `number` | `1` | no |
| <a name="input_required_linear_history"></a> [required\_linear\_history](#input\_required\_linear\_history) | Require a linear history on the protected branch, which blocks merge commits. Only has an effect when branch\_protection is enabled. | `bool` | `true` | no |
| <a name="input_required_status_checks"></a> [required\_status\_checks](#input\_required\_status\_checks) | Status checks that must pass before a PR can merge | <pre>list(object({<br/>    context        = string<br/>    integration_id = optional(number)<br/>  }))</pre> | `[]` | no |
| <a name="input_ruleset_bypass_team_ids"></a> [ruleset\_bypass\_team\_ids](#input\_ruleset\_bypass\_team\_ids) | Team database IDs allowed to bypass the CI status checks ruleset | `list(number)` | `[]` | no |
| <a name="input_strict_required_status_checks"></a> [strict\_required\_status\_checks](#input\_strict\_required\_status\_checks) | Require branches to be up to date before merging (strict status checks). Defaults to true when merge\_queue is not enabled, false when it is. Set explicitly to override the default for a specific repository. | `bool` | `null` | no |
| <a name="input_tag_rulesets"></a> [tag\_rulesets](#input\_tag\_rulesets) | Tag protection rulesets. Each entry creates two ruleset resources for the<br/>given ref patterns: one allowing tag creation only to the listed GitHub<br/>App IDs (nobody, if left empty), and one blocking tag updates and<br/>deletions for everyone unconditionally, with no bypass. Intended for<br/>marker/automation tags that a specific trusted CI identity creates and<br/>that should otherwise be immutable. | <pre>list(object({<br/>    name                    = string<br/>    ref_patterns            = list(string)<br/>    creation_bypass_app_ids = optional(list(number), [])<br/>  }))</pre> | `[]` | no |
| <a name="input_teams"></a> [teams](#input\_teams) | Teams with access to this repository. permission is pull, push, maintain, triage, admin, or the name of a custom repository role (see organization.tf). | <pre>list(object({<br/>    team_id    = string<br/>    permission = string<br/>  }))</pre> | `[]` | no |
| <a name="input_use_public_template"></a> [use\_public\_template](#input\_use\_public\_template) | Use the public\_template repository as the template for a new repository | `bool` | `true` | no |
| <a name="input_users"></a> [users](#input\_users) | Users with access to this repository | <pre>list(object({<br/>    username   = string<br/>    permission = string<br/>  }))</pre> | `[]` | no |
| <a name="input_visibility"></a> [visibility](#input\_visibility) | Repository visibility (public or private) | `string` | `"public"` | no |
| <a name="input_vulnerability_alerts"></a> [vulnerability\_alerts](#input\_vulnerability\_alerts) | Enable or disable dependabot vulnerability alerts | `bool` | `false` | no |
