# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "projects_genai_foundry_dev" {
  source = "git::https://github.com/geral-qempire/terraform-projects.git?ref=projects/genai/foundry-dev/v1.0.0"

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
| <a name="requirement_time"></a> [time](#requirement\_time) | >= 0.9 |

## Providers

No providers.

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_genai_foundry"></a> [genai\_foundry](#module\_genai\_foundry) | git::https://github.com/geral-qempire/terraform-stacks.git//stacks/genai_foundry | n/a |

## Resources

No resources.

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_environment"></a> [environment](#input\_environment) | Deployment environment. | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Azure region for all resources. | `string` | n/a | yes |
| <a name="input_network_security"></a> [network\_security](#input\_network\_security) | Network security posture (public, selected\_networks, disabled). | `string` | n/a | yes |
| <a name="input_project_name"></a> [project\_name](#input\_project\_name) | Short project identifier used in resource names. | `string` | n/a | yes |
| <a name="input_subscription_id"></a> [subscription\_id](#input\_subscription\_id) | Azure subscription ID for the deployment. | `string` | n/a | yes |
| <a name="input_tier"></a> [tier](#input\_tier) | Infrastructure tier (bronze, silver, gold). | `string` | n/a | yes |
| <a name="input_contributor_group_ids"></a> [contributor\_group\_ids](#input\_contributor\_group\_ids) | Azure AD group object IDs to grant Contributor access. | `list(string)` | `[]` | no |
| <a name="input_firewall_ip_rules"></a> [firewall\_ip\_rules](#input\_firewall\_ip\_rules) | List of IP addresses or CIDR ranges to allow through the firewall. | `list(string)` | `[]` | no |
| <a name="input_private_dns_zone_ids"></a> [private\_dns\_zone\_ids](#input\_private\_dns\_zone\_ids) | Map of subresource type to existing Private DNS Zone ID. | `map(string)` | `{}` | no |
| <a name="input_reader_group_ids"></a> [reader\_group\_ids](#input\_reader\_group\_ids) | Azure AD group object IDs to grant Reader access. | `list(string)` | `[]` | no |
| <a name="input_subnet_agent_address_prefixes"></a> [subnet\_agent\_address\_prefixes](#input\_subnet\_agent\_address\_prefixes) | Address prefixes for auto-created agent subnet. | `list(string)` | <pre>[<br/>  "10.0.2.0/24"<br/>]</pre> | no |
| <a name="input_subnet_id_agent"></a> [subnet\_id\_agent](#input\_subnet\_id\_agent) | Existing subnet ID delegated to Microsoft.App/environments for Agent VNet injection. | `string` | `null` | no |
| <a name="input_subnet_id_private_endpoint"></a> [subnet\_id\_private\_endpoint](#input\_subnet\_id\_private\_endpoint) | Existing subnet ID for private endpoints. If null, a new subnet is created. | `string` | `null` | no |
| <a name="input_subnet_pe_address_prefixes"></a> [subnet\_pe\_address\_prefixes](#input\_subnet\_pe\_address\_prefixes) | Address prefixes for auto-created private endpoint subnet. | `list(string)` | <pre>[<br/>  "10.0.1.0/24"<br/>]</pre> | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Additional tags to apply to all resources. | `map(string)` | `{}` | no |
| <a name="input_vnet_address_space"></a> [vnet\_address\_space](#input\_vnet\_address\_space) | Address space for auto-created VNet. | `list(string)` | <pre>[<br/>  "10.0.0.0/16"<br/>]</pre> | no |
| <a name="input_vnet_id"></a> [vnet\_id](#input\_vnet\_id) | Existing VNet ID. If null, a new VNet is created when network\_security != public. | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_ai_search_name"></a> [ai\_search\_name](#output\_ai\_search\_name) | Name of the AI Search service. |
| <a name="output_cosmosdb_name"></a> [cosmosdb\_name](#output\_cosmosdb\_name) | Name of the Cosmos DB account. |
| <a name="output_foundry_endpoint"></a> [foundry\_endpoint](#output\_foundry\_endpoint) | Endpoint URL of the Foundry account. |
| <a name="output_foundry_id"></a> [foundry\_id](#output\_foundry\_id) | Resource ID of the Foundry account. |
| <a name="output_foundry_name"></a> [foundry\_name](#output\_foundry\_name) | Name of the Foundry account. |
| <a name="output_foundry_principal_id"></a> [foundry\_principal\_id](#output\_foundry\_principal\_id) | Principal ID of the Foundry account managed identity. |
| <a name="output_resource_group_name"></a> [resource\_group\_name](#output\_resource\_group\_name) | Name of the Foundry resource group. |
| <a name="output_storage_account_name"></a> [storage\_account\_name](#output\_storage\_account\_name) | Name of the Storage Account. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-05-22)

- :twisted_rightwards_arrows:**[PR #85](https://github.com/geral-qempire/terraform-projects/pull/85)** - Add foundry-dev project for new Foundry stack
- Add foundry-dev project deploying new genai_foundry stack<br><br>Configures the dev environment for the new Microsoft Foundry stack with:<br>- Bronze tier, disabled networking (full private endpoint isolation)<br>- Auto-provisioned VNet with PE and agent subnets<br>- RBAC group assignments for readers and contributors<br><br>Co-authored-by: Cursor <cursoragent@cursor.com>