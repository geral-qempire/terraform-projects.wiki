# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "projects_tango_dev" {
  source = "git::https://github.com/geral-qempire/terraform-projects.git?ref=projects/tango/dev/v1.0.2"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

No providers.

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_stacks_resource_group_stack"></a> [stacks\_resource\_group\_stack](#module\_stacks\_resource\_group\_stack) | git::https://github.com/geral-qempire/terraform-stacks.git | stacks/resource_group_stack/v1.0.1 |

## Resources

No resources.

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_application_code"></a> [application\_code](#input\_application\_code) | Application code tag. | `string` | n/a | yes |
| <a name="input_application_name"></a> [application\_name](#input\_application\_name) | Application name tag. | `string` | n/a | yes |
| <a name="input_business_unit"></a> [business\_unit](#input\_business\_unit) | Business unit tag. | `string` | n/a | yes |
| <a name="input_cost_center"></a> [cost\_center](#input\_cost\_center) | Cost center tag. | `string` | n/a | yes |
| <a name="input_environment"></a> [environment](#input\_environment) | Environment short name (dev, qua, prd, ...). | `string` | n/a | yes |
| <a name="input_infra_subscription_id"></a> [infra\_subscription\_id](#input\_infra\_subscription\_id) | Subscription ID that will host the resource group. | `string` | n/a | yes |
| <a name="input_project_name"></a> [project\_name](#input\_project\_name) | Project identifier consumed by the az\_name\_generator module. | `string` | n/a | yes |
| <a name="input_additional_tags"></a> [additional\_tags](#input\_additional\_tags) | Optional extra tags merged into the base tag set. | `map(string)` | `{}` | no |
| <a name="input_alert_access_principals"></a> [alert\_access\_principals](#input\_alert\_access\_principals) | Principals that should receive the BDSO Alert Operator role over the resource group. | <pre>list(object({<br/>    name = string<br/>    type = string<br/>  }))</pre> | `[]` | no |
| <a name="input_location"></a> [location](#input\_location) | Azure region where the resource group will be created. | `string` | `"North Europe"` | no |
| <a name="input_name_random_postfix"></a> [name\_random\_postfix](#input\_name\_random\_postfix) | Toggle to append a random postfix to the generated resource group name. | `bool` | `false` | no |
| <a name="input_read_access_principals"></a> [read\_access\_principals](#input\_read\_access\_principals) | Principals that should receive Reader over the resource group. | <pre>list(object({<br/>    name = string<br/>    type = string<br/>  }))</pre> | `[]` | no |
| <a name="input_write_access_principals"></a> [write\_access\_principals](#input\_write\_access\_principals) | Principals that should receive Contributor over the resource group. | <pre>list(object({<br/>    name = string<br/>    type = string<br/>  }))</pre> | `[]` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_generated_name_seed"></a> [generated\_name\_seed](#output\_generated\_name\_seed) | Base name returned by the az\_name\_generator module. |
| <a name="output_rbac_alert_assignment_ids"></a> [rbac\_alert\_assignment\_ids](#output\_rbac\_alert\_assignment\_ids) | Role assignment IDs for the alert profile. |
| <a name="output_rbac_read_assignment_ids"></a> [rbac\_read\_assignment\_ids](#output\_rbac\_read\_assignment\_ids) | Role assignment IDs for the read profile. |
| <a name="output_rbac_write_assignment_ids"></a> [rbac\_write\_assignment\_ids](#output\_rbac\_write\_assignment\_ids) | Role assignment IDs for the write profile. |
| <a name="output_resource_group_id"></a> [resource\_group\_id](#output\_resource\_group\_id) | Resource ID of the deployed resource group. |
| <a name="output_resource_group_location"></a> [resource\_group\_location](#output\_resource\_group\_location) | Azure region where the resource group resides. |
| <a name="output_resource_group_name"></a> [resource\_group\_name](#output\_resource\_group\_name) | Generated resource group name. |
| <a name="output_resource_group_subscription_id"></a> [resource\_group\_subscription\_id](#output\_resource\_group\_subscription\_id) | Subscription ID hosting the resource group. |
| <a name="output_resource_group_tags"></a> [resource\_group\_tags](#output\_resource\_group\_tags) | Final tag set applied to the resource group. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.2` (2025-12-04)

- :twisted_rightwards_arrows:**[PR #15](https://github.com/geral-qempire/terraform-projects/pull/15)** - Dev
- Update tango dev & qa
- Update tango dev & qa
- Update projects

## `v1.0.1` (2025-12-04)

- :twisted_rightwards_arrows:**[PR #10](https://github.com/geral-qempire/terraform-projects/pull/10)** - update tango
- Update tango project
- Update main.tf
- Update terraform.tfvars

## `v1.0.0` (2025-12-04)

- :twisted_rightwards_arrows:**[PR #9](https://github.com/geral-qempire/terraform-projects/pull/9)** - Dev
- Create env0.workflow.yml
- Add env0-discovery.yml
- update tango dev
- Update env0.workflow.yml
- Update env0.workflow.yml
- Update env0.workflow.yml
- Update env0.workflow.yml
- Update env0.workflow.yml
- Update env0.workflow.yml
- Update env0.workflow.yml
- Update env0.workflow.yml
- Create main.tf