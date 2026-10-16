# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_vcn" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/vcn/v2.0.0"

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
| [oci_core_internet_gateway.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/core_internet_gateway) | resource |
| [oci_core_nat_gateway.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/core_nat_gateway) | resource |
| [oci_core_route_table.private](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/core_route_table) | resource |
| [oci_core_route_table.public](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/core_route_table) | resource |
| [oci_core_security_list.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/core_security_list) | resource |
| [oci_core_service_gateway.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/core_service_gateway) | resource |
| [oci_core_vcn.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/core_vcn) | resource |
| [oci_core_services.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/data-sources/core_services) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_add_service_gateway_to_public_rt"></a> [add\_service\_gateway\_to\_public\_rt](#input\_add\_service\_gateway\_to\_public\_rt) | (Optional) Whether to add a Service Gateway route to the public route table. Defaults to false because OCI rejects combining an Internet Gateway and an 'All Services' Service Gateway route in the same route table. | `bool` | `false` | no |
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | (Required) The OCID of the compartment in which to create the VCN. | `string` | n/a | yes |
| <a name="input_create_internet_gateway"></a> [create\_internet\_gateway](#input\_create\_internet\_gateway) | (Optional) Whether to create an Internet Gateway and public route table. Defaults to false (secure). Set to true only for subnets that must be reachable from the internet. | `bool` | `false` | no |
| <a name="input_create_nat_gateway"></a> [create\_nat\_gateway](#input\_create\_nat\_gateway) | (Optional) Whether to create a NAT Gateway and private route table. | `bool` | `false` | no |
| <a name="input_create_service_gateway"></a> [create\_service\_gateway](#input\_create\_service\_gateway) | (Optional) Whether to create a Service Gateway. When enabled, a service route is added to the private route table (and optionally the public route table — see add\_service\_gateway\_to\_public\_rt). | `bool` | `false` | no |
| <a name="input_vcn_cidr_blocks"></a> [vcn\_cidr\_blocks](#input\_vcn\_cidr\_blocks) | (Optional) (Updatable) The list of one or more IPv4 CIDR blocks for the VCN. | `list(string)` | <pre>[<br/>  "10.0.0.0/16"<br/>]</pre> | no |
| <a name="input_vcn_defined_tags"></a> [vcn\_defined\_tags](#input\_vcn\_defined\_tags) | (Optional) (Updatable) Defined tags for all resources created by this module (VCN, gateways, route tables, and security list). | `map(string)` | `{}` | no |
| <a name="input_vcn_display_name"></a> [vcn\_display\_name](#input\_vcn\_display\_name) | (Optional) (Updatable) A user-friendly name for the VCN. | `string` | `"vcn"` | no |
| <a name="input_vcn_dns_label"></a> [vcn\_dns\_label](#input\_vcn\_dns\_label) | (Optional) A DNS label for the VCN, used in conjunction with the VNIC's hostname and subnet's DNS label to form a fully qualified domain name (FQDN). Must match ^[a-z][a-z0-9]{0,14}$ or be null. | `string` | `null` | no |
| <a name="input_vcn_freeform_tags"></a> [vcn\_freeform\_tags](#input\_vcn\_freeform\_tags) | (Optional) (Updatable) Free-form tags for all resources created by this module (VCN, gateways, route tables, and security list). | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_internet_gateway_id"></a> [internet\_gateway\_id](#output\_internet\_gateway\_id) | OCID of the Internet Gateway. Returns null when create\_internet\_gateway is false. |
| <a name="output_nat_gateway_id"></a> [nat\_gateway\_id](#output\_nat\_gateway\_id) | OCID of the NAT Gateway. Returns null when create\_nat\_gateway is false. |
| <a name="output_private_route_table_id"></a> [private\_route\_table\_id](#output\_private\_route\_table\_id) | OCID of the private route table. Returns null when create\_nat\_gateway is false. |
| <a name="output_public_route_table_id"></a> [public\_route\_table\_id](#output\_public\_route\_table\_id) | OCID of the public route table. Returns null when create\_internet\_gateway is false. |
| <a name="output_security_list_id"></a> [security\_list\_id](#output\_security\_list\_id) | OCID of the security list created by this module. Note: this is not the OCI-managed default security list auto-created with the VCN; that OCID is available via the default\_security\_list\_id attribute on the oci\_core\_vcn resource. |
| <a name="output_service_gateway_id"></a> [service\_gateway\_id](#output\_service\_gateway\_id) | OCID of the Service Gateway. Returns null when create\_service\_gateway is false. |
| <a name="output_vcn_cidr_blocks"></a> [vcn\_cidr\_blocks](#output\_vcn\_cidr\_blocks) | The list of IPv4 CIDR blocks assigned to the VCN. |
| <a name="output_vcn_id"></a> [vcn\_id](#output\_vcn\_id) | OCID of the VCN. |

<!-- END_TF_DOCS -->

# Changelog

## `v2.0.0` (2026-10-16)

- :twisted_rightwards_arrows:**[PR #55](https://github.com/langburd/terraform-oci-free-tier-modules/pull/55)** - feat!: require OCI provider v9
- chore(deps): update terraform oci to v9
- feat!: require OCI provider v9<br><br>Modules now require oracle/oci >= 9.0, < 10.0 (replaces Renovate's<br>"< 9.11", which dropped the lower bound). Examples use ~> 9.0.<br>The only v9 breaking change (removal of distributed_database) does<br>not affect any module.<br><br>BREAKING CHANGE: consumers must use oracle/oci v9.

<!-- techpivot/terraform-module-releaser:release-pr:1:langburd/terraform-oci-free-tier-modules#55 -->

## `v1.1.2` (2026-06-20)

- :twisted_rightwards_arrows:**[PR #52](https://github.com/langburd/terraform-oci-free-tier-modules/pull/52)** - fix: ignore OCI auto-applied Oracle-Tags defined_tags drift
- fix: ignore OCI auto-applied Oracle-Tags defined_tags drift<br><br>OCI automatically injects Oracle-Tags.CreatedBy and Oracle-Tags.CreatedOn<br>into every resource's defined_tags at creation time. Without ignore_changes,<br>every plan shows spurious in-place updates removing these tags.<br><br>Add lifecycle { ignore_changes = [defined_tags] } to all resources across<br>all 26 modules that accept defined_tags.

## `v1.1.1` (2026-06-20)

- :twisted_rightwards_arrows:**[PR #51](https://github.com/langburd/terraform-oci-free-tier-modules/pull/51)** - fix(vcn): gate Service Gateway route on public RT behind opt-in flag
- fix(vcn): gate Service Gateway route on public RT behind opt-in flag<br><br>OCI rejects a route table that contains both an Internet Gateway route<br>and a Service Gateway route for 'All Services in Oracle Services Network'.<br>Previously, create_service_gateway=true always added the SGW route to<br>both the public and private route tables, causing a 400-InvalidParameter<br>on apply.<br><br>Fix: add add_service_gateway_to_public_rt (default false) to guard the<br>dynamic block in the public route table. The private route table is<br>unaffected — its SGW route is always added when create_service_gateway=true.<br>Existing callers are not broken by this change (the default suppresses<br>what was previously an always-applied but invalid rule).
- fix(vcn): address code review findings<br><br>- oci/vcn/main.tf: add lifecycle.precondition to oci_core_route_table.public<br>  guarding add_service_gateway_to_public_rt requires create_service_gateway=true<br>- oci/vcn/tests/vcn.tftest.hcl: update stale comment in all_gateways run<br>  (SGW routes private RT by default; public RT is opt-in)<br>- oci/vcn/tests/vcn.tftest.hcl: add sgw_in_public_rt run covering<br>  add_service_gateway_to_public_rt=true code path

## `v1.1.0` (2026-04-04)

- :twisted_rightwards_arrows:**[PR #37](https://github.com/langburd/terraform-oci-free-tier-modules/pull/37)** - security: implement 30-finding remediation plan across 14 OCI modules
- feat: constrain OCI provider version to >= 6.0, < 7.0 across all modules<br><br>Prevents consumers from accidentally pulling in breaking OCI provider v7 release.<br><br>Updated providers.tf in 22 modules:<br>- apm<br>- autonomous_database<br>- bastion<br>- block_volume<br>- budget<br>- certificates<br>- compute<br>- connector_hub<br>- email_delivery<br>- identity<br>- load_balancer<br>- logging<br>- monitoring<br>- mysql<br>- network_load_balancer<br>- nosql<br>- notifications<br>- object_storage<br>- subnet<br>- vault<br>- vcn<br>- vpn<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(vcn,subnet): change IGW default to false, clarify security list, improve subnet DNS label desc<br><br>- vcn: change create_internet_gateway default from true to false (M-4, breaking change)<br>- vcn: add note to security list comment clarifying OCI implicit allow-all egress is not replicated (H-5)<br>- vcn: update tests — rename default run, add creates_igw_when_enabled, add IGW=true to all_gateways, rename no_gateways to no_internet_gateway<br>- subnet: improve subnet_dns_label description with examples and FQDN usage context (L-2)<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- docs(vcn): improve IGW variable description and remove redundant test run<br><br>- Enhanced create_internet_gateway description to clarify the security default (false) and when to enable it<br>- Moved unique security list compartment assertion from no_internet_gateway run into default_creates_vcn_no_igw<br>- Removed redundant no_internet_gateway run that duplicated all gateway-count assertions already tested in default_creates_vcn_no_igw<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- Bump Terraform requirement to >= 1.0 and OCI provider to >= 8.0<br><br>Relaxed minimum Terraform version from 1.6.4 to 1.0 across all modules and examples to improve compatibility. Updated OCI provider constraint from >= 6.0 to >= 8.0 (< 9.0 for modules, ~> 8.0 for examples) to align with latest provider capabilities. Updated README documentation to reflect new version requirements.

## `v1.0.0` (2026-04-04)

- :twisted_rightwards_arrows:**[PR #31](https://github.com/langburd/terraform-oci-free-tier-modules/pull/31)** - feat(phase1): add foundation modules — vcn, subnet, compute, block_volume, object_storage
- feat(vcn): add VCN module with internet, NAT, and service gateways<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(vcn): address code review findings<br><br>- Wrap service local in try() to avoid panic when no OSN service matches<br>- Add explanatory comment on empty security list resource<br>- Update README with Notes section documenting empty security list behavior<br>- Fix vcn_defined_tags/vcn_freeform_tags descriptions to reflect all resources<br>- Rename output default_security_list_id -> security_list_id to avoid confusion with OCI-managed default<br>- Add plan-level assertions to all_gateways test verifying SGW route wiring<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(vcn): add precondition to guard against null OSN service<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(phase1): address PR review findings<br><br>- oci/object_storage/variables.tf: add (Required)/(Optional)/(Updatable)<br>  annotations to all variable descriptions<br>- oci/vcn/outputs.tf: fix security_list_id description to reference<br>  default_security_list_id attribute, not vcn_id output<br>- oci/vcn/main.tf: fix nonexistent oci_core_security_list_management<br>  reference; move tags to end of oci_core_vcn resource block<br>- oci/vcn/README.md: same security list resource name fix<br>- oci/block_volume/variables.tf: fix contradictory vpus_per_gb error<br>  message ("above 20" -> "of 20 and above")<br>- oci/block_volume/README.md: same VPU threshold wording fix<br>- oci/compute/variables.tf: add sensitive = true to ssh_authorized_keys<br>- oci/compute/outputs.tf: clarify instance_public_ip null condition<br>- oci/compute/tests: add rejects_boot_volume_above_200 test<br>- oci/block_volume/tests: add rejects_invalid_compartment_id test<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>