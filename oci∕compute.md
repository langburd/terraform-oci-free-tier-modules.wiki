# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_compute" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/compute/v2.0.0"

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
| [oci_core_instance.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/core_instance) | resource |
| [oci_identity_availability_domains.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/data-sources/identity_availability_domains) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_assign_public_ip"></a> [assign\_public\_ip](#input\_assign\_public\_ip) | (Optional) Whether to assign a public IP to the instance's primary VNIC. Defaults to false (secure). Set to true only when the instance must be reachable from the internet. | `bool` | `false` | no |
| <a name="input_availability_domain_number"></a> [availability\_domain\_number](#input\_availability\_domain\_number) | (Optional) 1-indexed availability domain number used to select the AD for the instance. | `number` | `1` | no |
| <a name="input_boot_volume_size_in_gbs"></a> [boot\_volume\_size\_in\_gbs](#input\_boot\_volume\_size\_in\_gbs) | (Optional) Size of the boot volume in GBs. | `number` | `50` | no |
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | (Required) The OCID of the compartment in which to create the compute instance. | `string` | n/a | yes |
| <a name="input_compute_defined_tags"></a> [compute\_defined\_tags](#input\_compute\_defined\_tags) | (Optional) (Updatable) Defined tags for the compute instance. | `map(string)` | `{}` | no |
| <a name="input_compute_freeform_tags"></a> [compute\_freeform\_tags](#input\_compute\_freeform\_tags) | (Optional) (Updatable) Free-form tags for the compute instance. | `map(string)` | `{}` | no |
| <a name="input_image_id"></a> [image\_id](#input\_image\_id) | (Required) The OCID of the image to use for the instance boot volume. | `string` | n/a | yes |
| <a name="input_instance_display_name"></a> [instance\_display\_name](#input\_instance\_display\_name) | (Optional) A user-friendly name for the instance. | `string` | `"instance"` | no |
| <a name="input_nsg_ids"></a> [nsg\_ids](#input\_nsg\_ids) | (Optional) List of Network Security Group OCIDs to associate with the instance's primary VNIC. | `list(string)` | `[]` | no |
| <a name="input_shape"></a> [shape](#input\_shape) | (Optional) The shape of the instance. Must be one of the supported Free Tier shapes. | `string` | `"VM.Standard.E2.1.Micro"` | no |
| <a name="input_shape_memory_in_gbs"></a> [shape\_memory\_in\_gbs](#input\_shape\_memory\_in\_gbs) | (Optional) Amount of memory in GBs for Flex shapes. Ignored for fixed shapes. | `number` | `6` | no |
| <a name="input_shape_ocpus"></a> [shape\_ocpus](#input\_shape\_ocpus) | (Optional) Number of OCPUs for Flex shapes. Ignored for fixed shapes. | `number` | `1` | no |
| <a name="input_ssh_authorized_keys"></a> [ssh\_authorized\_keys](#input\_ssh\_authorized\_keys) | (Optional) One or more public SSH keys to place in the instance's authorized\_keys file. Null omits the key from instance metadata. | `string` | `null` | no |
| <a name="input_subnet_id"></a> [subnet\_id](#input\_subnet\_id) | (Required) The OCID of the subnet in which to place the instance's primary VNIC. | `string` | n/a | yes |
| <a name="input_user_data"></a> [user\_data](#input\_user\_data) | (Optional) Base64-encoded cloud-init user data to pass to the instance. Treat cloud-init scripts as trusted code — they run as root on first boot and are visible in the OCI console. Null omits user\_data from instance metadata. | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_availability_domain"></a> [availability\_domain](#output\_availability\_domain) | Availability domain in which the instance was launched. |
| <a name="output_instance_id"></a> [instance\_id](#output\_instance\_id) | OCID of the compute instance. |
| <a name="output_instance_private_ip"></a> [instance\_private\_ip](#output\_instance\_private\_ip) | Private IP address of the instance's primary VNIC. |
| <a name="output_instance_public_ip"></a> [instance\_public\_ip](#output\_instance\_public\_ip) | Public IP address of the instance. Returns null when no public IP is assigned (e.g., assign\_public\_ip is false or the subnet prohibits public IPs). |
| <a name="output_instance_state"></a> [instance\_state](#output\_instance\_state) | Current state of the instance (e.g. RUNNING, STOPPED). |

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
- fix(compute): apply security remediations C-4, H-2, M-7, M-10, CKV_OCI_4, CKV_OCI_5<br><br>- Default assign_public_ip to false (breaking: secure by default)<br>- Add SSH key format validation (ssh-rsa, ssh-ed25519, ecdsa-sha2-nistp256)<br>- Improve user_data description with security warning (runs as root)<br>- Mark public_ip and private_ip outputs sensitive = true<br>- Enable PV encryption in transit (launch_options)<br>- Disable legacy IMDS endpoints (instance_options)<br>- Update tests: assert new defaults and add rejects_invalid_ssh_key run<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- Bump Terraform requirement to >= 1.0 and OCI provider to >= 8.0<br><br>Relaxed minimum Terraform version from 1.6.4 to 1.0 across all modules and examples to improve compatibility. Updated OCI provider constraint from >= 6.0 to >= 8.0 (< 9.0 for modules, ~> 8.0 for examples) to align with latest provider capabilities. Updated README documentation to reflect new version requirements.

## `v1.0.0` (2026-04-04)

- :twisted_rightwards_arrows:**[PR #31](https://github.com/langburd/terraform-oci-free-tier-modules/pull/31)** - feat(phase1): add foundation modules — vcn, subnet, compute, block_volume, object_storage
- feat(compute): add compute module for AMD Micro and Ampere A1 Flex<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(compute): move tags to end of resource block per conventions<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(compute): address output null handling and AD number upper bound<br><br>- instance_public_ip now returns null (not "") when assign_public_ip is false<br>- availability_domain_number validation now enforces upper bound of 3<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(phase1): address PR review findings<br><br>- oci/object_storage/variables.tf: add (Required)/(Optional)/(Updatable)<br>  annotations to all variable descriptions<br>- oci/vcn/outputs.tf: fix security_list_id description to reference<br>  default_security_list_id attribute, not vcn_id output<br>- oci/vcn/main.tf: fix nonexistent oci_core_security_list_management<br>  reference; move tags to end of oci_core_vcn resource block<br>- oci/vcn/README.md: same security list resource name fix<br>- oci/block_volume/variables.tf: fix contradictory vpus_per_gb error<br>  message ("above 20" -> "of 20 and above")<br>- oci/block_volume/README.md: same VPU threshold wording fix<br>- oci/compute/variables.tf: add sensitive = true to ssh_authorized_keys<br>- oci/compute/outputs.tf: clarify instance_public_ip null condition<br>- oci/compute/tests: add rejects_boot_volume_above_200 test<br>- oci/block_volume/tests: add rejects_invalid_compartment_id test<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>