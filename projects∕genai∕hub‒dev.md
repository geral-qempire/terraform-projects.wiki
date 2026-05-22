# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "projects_genai_hub_dev" {
  source = "git::https://github.com/geral-qempire/terraform-projects.git?ref=projects/genai/hub-dev/v1.2.0"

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
| <a name="module_genai_hub"></a> [genai\_hub](#module\_genai\_hub) | git::https://github.com/geral-qempire/terraform-stacks.git//stacks/genai_hub | n/a |

## Resources

No resources.

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_environment"></a> [environment](#input\_environment) | Deployment environment. | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Azure region for all resources. | `string` | n/a | yes |
| <a name="input_network_security"></a> [network\_security](#input\_network\_security) | Network security posture (public, inbound\_safe, inbound\_outbound\_safe). | `string` | n/a | yes |
| <a name="input_project_name"></a> [project\_name](#input\_project\_name) | Short project identifier used in resource names. | `string` | n/a | yes |
| <a name="input_subscription_id"></a> [subscription\_id](#input\_subscription\_id) | Azure subscription ID for the deployment. | `string` | n/a | yes |
| <a name="input_tier"></a> [tier](#input\_tier) | Infrastructure tier (poc\_dev, prod, prod\_critical). | `string` | n/a | yes |
| <a name="input_ai_services_name"></a> [ai\_services\_name](#input\_ai\_services\_name) | Name override for the AI Services account. If empty, auto-generated. | `string` | `""` | no |
| <a name="input_contributor_group_ids"></a> [contributor\_group\_ids](#input\_contributor\_group\_ids) | Azure AD group object IDs to grant Contributor access across all hub resources. | `list(string)` | `[]` | no |
| <a name="input_enable_ai_search"></a> [enable\_ai\_search](#input\_enable\_ai\_search) | Deploy an AI Search service. | `bool` | `false` | no |
| <a name="input_enable_sql_database"></a> [enable\_sql\_database](#input\_enable\_sql\_database) | Deploy a SQL database. | `bool` | `false` | no |
| <a name="input_enable_storage_datalake"></a> [enable\_storage\_datalake](#input\_enable\_storage\_datalake) | Deploy an HNS-enabled (Data Lake Gen2) storage account. | `bool` | `false` | no |
| <a name="input_outbound_fqdn_rules"></a> [outbound\_fqdn\_rules](#input\_outbound\_fqdn\_rules) | Custom FQDNs for managed network firewall. | `list(string)` | `[]` | no |
| <a name="input_private_dns_zone_ids"></a> [private\_dns\_zone\_ids](#input\_private\_dns\_zone\_ids) | Map of subresource type to existing Private DNS Zone ID. | `map(string)` | `{}` | no |
| <a name="input_reader_group_ids"></a> [reader\_group\_ids](#input\_reader\_group\_ids) | Azure AD group object IDs to grant Reader access across all hub resources. | `list(string)` | `[]` | no |
| <a name="input_sql_azuread_administrator"></a> [sql\_azuread\_administrator](#input\_sql\_azuread\_administrator) | Azure AD administrator for the SQL server. | <pre>object({<br/>    login_username              = string<br/>    object_id                   = string<br/>    azuread_authentication_only = optional(bool, true)<br/>  })</pre> | `null` | no |
| <a name="input_storage_datalake_pe_subresources"></a> [storage\_datalake\_pe\_subresources](#input\_storage\_datalake\_pe\_subresources) | PE sub-resources for the Data Lake storage account. | `list(string)` | <pre>[<br/>  "blob",<br/>  "dfs"<br/>]</pre> | no |
| <a name="input_storage_pe_subresources"></a> [storage\_pe\_subresources](#input\_storage\_pe\_subresources) | PE sub-resources for the main storage account. | `list(string)` | <pre>[<br/>  "blob"<br/>]</pre> | no |
| <a name="input_subnet_address_prefixes"></a> [subnet\_address\_prefixes](#input\_subnet\_address\_prefixes) | Address prefixes for auto-created PE subnet. | `list(string)` | <pre>[<br/>  "10.0.1.0/24"<br/>]</pre> | no |
| <a name="input_subnet_id"></a> [subnet\_id](#input\_subnet\_id) | Existing subnet ID for private endpoints. If null, a new subnet is created. | `string` | `null` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Additional tags to apply to all resources. | `map(string)` | `{}` | no |
| <a name="input_vnet_address_space"></a> [vnet\_address\_space](#input\_vnet\_address\_space) | Address space for auto-created VNet. | `list(string)` | <pre>[<br/>  "10.0.0.0/16"<br/>]</pre> | no |
| <a name="input_vnet_id"></a> [vnet\_id](#input\_vnet\_id) | Existing VNet ID. If null, a new VNet is created when network\_security != public. | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_ai_services_endpoint"></a> [ai\_services\_endpoint](#output\_ai\_services\_endpoint) | Endpoint URL of the AI Services account. |
| <a name="output_hub_id"></a> [hub\_id](#output\_hub\_id) | Resource ID of the AI Hub workspace. |
| <a name="output_hub_principal_id"></a> [hub\_principal\_id](#output\_hub\_principal\_id) | Principal ID of the AI Hub managed identity. |
| <a name="output_hub_workspace_id"></a> [hub\_workspace\_id](#output\_hub\_workspace\_id) | Immutable workspace ID (GUID) of the AI Hub. Used by project deployments. |
| <a name="output_resource_group_name"></a> [resource\_group\_name](#output\_resource\_group\_name) | Name of the hub resource group. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.2.0` (2026-05-12)

- :twisted_rightwards_arrows:**[PR #84](https://github.com/geral-qempire/terraform-projects/pull/84)** - feat: uncomment project-dev and add RBAC group IDs
- feat: add reader and contributor AD group IDs to hub-dev<br><br>Co-authored-by: Cursor <cursoragent@cursor.com>

## `v1.1.0` (2026-05-12)

- :twisted_rightwards_arrows:**[PR #83](https://github.com/geral-qempire/terraform-projects/pull/83)** - feat: GenAI hub-dev deployment with RBAC profiles
- feat: pass reader_group_ids and contributor_group_ids to hub stack<br><br>Co-authored-by: Cursor <cursoragent@cursor.com>

## `v1.0.0` (2026-05-12)

- :twisted_rightwards_arrows:**[PR #81](https://github.com/geral-qempire/terraform-projects/pull/81)** - feat: GenAI hub-dev deployment
- feat: add GenAI hub-dev and project-dev deployments<br><br>Add two project deployments for the GenAI hub architecture:<br><br>- genai/hub-dev: deploys the AI Hub stack with inbound_outbound_safe<br>  networking, poc_dev tier, and 20 test FQDN outbound rules.<br>- genai/project-dev: scaffolded but commented out, pending hub<br>  deployment to obtain hub_workspace_id.<br><br>Removes old zamba project (cleared in prior cleanup).<br><br>Co-authored-by: Cursor <cursoragent@cursor.com>