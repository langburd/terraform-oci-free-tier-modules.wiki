# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_subnet" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/subnet/v2.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.0 |
| <a name="requirement_oci"></a> [oci](#requirement\_oci) | >= 9.0, < 10.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_oci"></a> [oci](#provider\_oci) | >= 9.0, < 10.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [oci_core_subnet.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/core_subnet) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_availability_domain"></a> [availability\_domain](#input\_availability\_domain) | (Optional) The availability domain for the subnet. Omit (null) for a regional subnet, which spans all ADs and is recommended. | `string` | `null` | no |
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | (Required) The OCID of the compartment in which to create the subnet. | `string` | n/a | yes |
| <a name="input_prohibit_internet_ingress"></a> [prohibit\_internet\_ingress](#input\_prohibit\_internet\_ingress) | (Optional) (Updatable) Whether to disallow ingress from the internet. Set to true for private subnets. | `bool` | `false` | no |
| <a name="input_route_table_id"></a> [route\_table\_id](#input\_route\_table\_id) | (Optional) (Updatable) The OCID of the route table to attach to the subnet. Defaults to the VCN's default route table when null. | `string` | `null` | no |
| <a name="input_security_list_ids"></a> [security\_list\_ids](#input\_security\_list\_ids) | (Optional) (Updatable) List of security list OCIDs to associate with the subnet. Defaults to the VCN's default security list when null. | `list(string)` | `null` | no |
| <a name="input_subnet_cidr_block"></a> [subnet\_cidr\_block](#input\_subnet\_cidr\_block) | (Required) The CIDR block assigned to the subnet (e.g. 10.0.1.0/24). | `string` | n/a | yes |
| <a name="input_subnet_defined_tags"></a> [subnet\_defined\_tags](#input\_subnet\_defined\_tags) | (Optional) (Updatable) Defined tags for the subnet. | `map(string)` | `{}` | no |
| <a name="input_subnet_display_name"></a> [subnet\_display\_name](#input\_subnet\_display\_name) | (Optional) (Updatable) A user-friendly name for the subnet. | `string` | `"subnet"` | no |
| <a name="input_subnet_dns_label"></a> [subnet\_dns\_label](#input\_subnet\_dns\_label) | (Optional) A DNS label for the subnet. Must be lowercase, start with a letter, max 15 chars (e.g. 'web', 'db01', 'private1'). Used to form FQDNs for VNICs in the subnet. Set to null to omit. | `string` | `null` | no |
| <a name="input_subnet_freeform_tags"></a> [subnet\_freeform\_tags](#input\_subnet\_freeform\_tags) | (Optional) (Updatable) Free-form tags for the subnet. | `map(string)` | `{}` | no |
| <a name="input_vcn_id"></a> [vcn\_id](#input\_vcn\_id) | (Required) The OCID of the VCN in which to create the subnet. | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_subnet_cidr_block"></a> [subnet\_cidr\_block](#output\_subnet\_cidr\_block) | The CIDR block assigned to the subnet. |
| <a name="output_subnet_id"></a> [subnet\_id](#output\_subnet\_id) | OCID of the subnet. |

<!-- END_TF_DOCS -->

# Changelog

## `v2.0.0` (2026-10-16)

- :twisted_rightwards_arrows:**[PR #55](https://github.com/langburd/terraform-oci-free-tier-modules/pull/55)** - feat!: require OCI provider v9
- chore(deps): update terraform oci to v9
- feat!: require OCI provider v9<br><br>Modules now require oracle/oci >= 9.0, < 10.0 (replaces Renovate's<br>"< 9.11", which dropped the lower bound). Examples use ~> 9.0.<br>The only v9 breaking change (removal of distributed_database) does<br>not affect any module.<br><br>BREAKING CHANGE: consumers must use oracle/oci v9.

<!-- techpivot/terraform-module-releaser:release-pr:1:langburd/terraform-oci-free-tier-modules#55 -->

## `v1.1.1` (2026-06-20)

- :twisted_rightwards_arrows:**[PR #52](https://github.com/langburd/terraform-oci-free-tier-modules/pull/52)** - fix: ignore OCI auto-applied Oracle-Tags defined_tags drift
- fix: ignore OCI auto-applied Oracle-Tags defined_tags drift<br><br>OCI automatically injects Oracle-Tags.CreatedBy and Oracle-Tags.CreatedOn<br>into every resource's defined_tags at creation time. Without ignore_changes,<br>every plan shows spurious in-place updates removing these tags.<br><br>Add lifecycle { ignore_changes = [defined_tags] } to all resources across<br>all 26 modules that accept defined_tags.

## `v1.1.0` (2026-04-04)

- :twisted_rightwards_arrows:**[PR #37](https://github.com/langburd/terraform-oci-free-tier-modules/pull/37)** - security: implement 30-finding remediation plan across 14 OCI modules
- feat: constrain OCI provider version to >= 6.0, < 7.0 across all modules<br><br>Prevents consumers from accidentally pulling in breaking OCI provider v7 release.<br><br>Updated providers.tf in 22 modules:<br>- apm<br>- autonomous_database<br>- bastion<br>- block_volume<br>- budget<br>- certificates<br>- compute<br>- connector_hub<br>- email_delivery<br>- identity<br>- load_balancer<br>- logging<br>- monitoring<br>- mysql<br>- network_load_balancer<br>- nosql<br>- notifications<br>- object_storage<br>- subnet<br>- vault<br>- vcn<br>- vpn<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(vcn,subnet): change IGW default to false, clarify security list, improve subnet DNS label desc<br><br>- vcn: change create_internet_gateway default from true to false (M-4, breaking change)<br>- vcn: add note to security list comment clarifying OCI implicit allow-all egress is not replicated (H-5)<br>- vcn: update tests — rename default run, add creates_igw_when_enabled, add IGW=true to all_gateways, rename no_gateways to no_internet_gateway<br>- subnet: improve subnet_dns_label description with examples and FQDN usage context (L-2)<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- Bump Terraform requirement to >= 1.0 and OCI provider to >= 8.0<br><br>Relaxed minimum Terraform version from 1.6.4 to 1.0 across all modules and examples to improve compatibility. Updated OCI provider constraint from >= 6.0 to >= 8.0 (< 9.0 for modules, ~> 8.0 for examples) to align with latest provider capabilities. Updated README documentation to reflect new version requirements.

## `v1.0.0` (2026-04-04)

- :twisted_rightwards_arrows:**[PR #31](https://github.com/langburd/terraform-oci-free-tier-modules/pull/31)** - feat(phase1): add foundation modules — vcn, subnet, compute, block_volume, object_storage
- feat(subnet): add subnet module<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(subnet): move tags to end of resource block per conventions<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(subnet): add validation for security_list_ids and availability_domain<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>