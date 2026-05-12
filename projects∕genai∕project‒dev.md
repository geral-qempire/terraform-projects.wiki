# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "projects_genai_project_dev" {
  source = "git::https://github.com/geral-qempire/terraform-projects.git?ref=projects/genai/project-dev/v1.1.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.6 |
| <a name="requirement_azapi"></a> [azapi](#requirement\_azapi) | >= 2.0 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | >= 4.0 |

## Providers

No providers.

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_genai_project"></a> [genai\_project](#module\_genai\_project) | git::https://github.com/geral-qempire/terraform-stacks.git//stacks/genai_project | n/a |

## Resources

No resources.

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_environment"></a> [environment](#input\_environment) | Deployment environment. | `string` | n/a | yes |
| <a name="input_hub_workspace_id"></a> [hub\_workspace\_id](#input\_hub\_workspace\_id) | Resource ID of the parent AI Hub workspace (from hub deployment output). | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Azure region for all resources. | `string` | n/a | yes |
| <a name="input_project_name"></a> [project\_name](#input\_project\_name) | Short project identifier used in resource names. | `string` | n/a | yes |
| <a name="input_subscription_id"></a> [subscription\_id](#input\_subscription\_id) | Azure subscription ID for the deployment. | `string` | n/a | yes |
| <a name="input_tier"></a> [tier](#input\_tier) | Infrastructure tier (poc\_dev, prod, prod\_critical). | `string` | n/a | yes |
| <a name="input_enable_ai_search"></a> [enable\_ai\_search](#input\_enable\_ai\_search) | Deploy an AI Search service for this project. | `bool` | `false` | no |
| <a name="input_enable_keyvault"></a> [enable\_keyvault](#input\_enable\_keyvault) | Deploy a key vault for this project. | `bool` | `false` | no |
| <a name="input_enable_sql_database"></a> [enable\_sql\_database](#input\_enable\_sql\_database) | Deploy a SQL database for this project. | `bool` | `false` | no |
| <a name="input_enable_storage"></a> [enable\_storage](#input\_enable\_storage) | Deploy a storage account for this project. | `bool` | `false` | no |
| <a name="input_enable_storage_datalake"></a> [enable\_storage\_datalake](#input\_enable\_storage\_datalake) | Deploy an HNS-enabled (Data Lake Gen2) storage account. | `bool` | `false` | no |
| <a name="input_sql_azuread_administrator"></a> [sql\_azuread\_administrator](#input\_sql\_azuread\_administrator) | Azure AD administrator for the SQL server. | <pre>object({<br/>    login_username              = string<br/>    object_id                   = string<br/>    azuread_authentication_only = optional(bool, true)<br/>  })</pre> | `null` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Additional tags to apply to all resources. | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_project_id"></a> [project\_id](#output\_project\_id) | Resource ID of the AI Project workspace. |
| <a name="output_project_name"></a> [project\_name](#output\_project\_name) | Name of the AI Project workspace. |
| <a name="output_project_principal_id"></a> [project\_principal\_id](#output\_project\_principal\_id) | Principal ID of the AI Project managed identity. |
| <a name="output_resource_group_name"></a> [resource\_group\_name](#output\_resource\_group\_name) | Name of the project resource group. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.0` (2026-05-12)

- :twisted_rightwards_arrows:**[PR #84](https://github.com/geral-qempire/terraform-projects/pull/84)** - feat: uncomment project-dev and add RBAC group IDs
- feat: uncomment project-dev deployment<br><br>Co-authored-by: Cursor <cursoragent@cursor.com>

## `v1.0.0` (2026-05-12)

- :twisted_rightwards_arrows:**[PR #81](https://github.com/geral-qempire/terraform-projects/pull/81)** - feat: GenAI hub-dev deployment
- feat: add GenAI hub-dev and project-dev deployments<br><br>Add two project deployments for the GenAI hub architecture:<br><br>- genai/hub-dev: deploys the AI Hub stack with inbound_outbound_safe<br>  networking, poc_dev tier, and 20 test FQDN outbound rules.<br>- genai/project-dev: scaffolded but commented out, pending hub<br>  deployment to obtain hub_workspace_id.<br><br>Removes old zamba project (cleared in prior cleanup).<br><br>Co-authored-by: Cursor <cursoragent@cursor.com>