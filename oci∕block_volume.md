# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_block_volume" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/block_volume/v2.0.0"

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
| [oci_core_volume.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/core_volume) | resource |
| [oci_core_volume_attachment.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/core_volume_attachment) | resource |
| [oci_core_volume_backup_policy_assignment.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/core_volume_backup_policy_assignment) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_attachment_type"></a> [attachment\_type](#input\_attachment\_type) | (Optional) The type of volume attachment. Must be 'iscsi' or 'paravirtualized'. | `string` | `"paravirtualized"` | no |
| <a name="input_availability_domain"></a> [availability\_domain](#input\_availability\_domain) | (Required) The availability domain in which to create the block volume. | `string` | n/a | yes |
| <a name="input_backup_policy_id"></a> [backup\_policy\_id](#input\_backup\_policy\_id) | (Optional) The OCID of a backup policy to assign to the volume. Null disables automated backups. Note: automated backups require paid storage -- free-tier users should leave this null. | `string` | `null` | no |
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | (Required) The OCID of the compartment in which to create the block volume. | `string` | n/a | yes |
| <a name="input_create_attachment"></a> [create\_attachment](#input\_create\_attachment) | (Optional) Whether to create a volume attachment to the instance specified by instance\_id. | `bool` | `false` | no |
| <a name="input_instance_id"></a> [instance\_id](#input\_instance\_id) | (Optional) The OCID of the instance to attach this volume to. Required when create\_attachment is true. | `string` | `null` | no |
| <a name="input_is_read_only"></a> [is\_read\_only](#input\_is\_read\_only) | (Optional) Whether the attachment is read-only. | `bool` | `false` | no |
| <a name="input_kms_key_id"></a> [kms\_key\_id](#input\_kms\_key\_id) | (Optional) The OCID of a KMS key to use for volume encryption (customer-managed key). Null uses Oracle-managed encryption. Note: CMK requires a paid OCI Vault -- free-tier users should leave this null. | `string` | `null` | no |
| <a name="input_volume_defined_tags"></a> [volume\_defined\_tags](#input\_volume\_defined\_tags) | (Optional) (Updatable) Defined tags for the block volume. | `map(string)` | `{}` | no |
| <a name="input_volume_display_name"></a> [volume\_display\_name](#input\_volume\_display\_name) | (Optional) A user-friendly name for the block volume. | `string` | `"block-volume"` | no |
| <a name="input_volume_freeform_tags"></a> [volume\_freeform\_tags](#input\_volume\_freeform\_tags) | (Optional) (Updatable) Free-form tags for the block volume. | `map(string)` | `{}` | no |
| <a name="input_volume_size_in_gbs"></a> [volume\_size\_in\_gbs](#input\_volume\_size\_in\_gbs) | (Optional) Size of the block volume in GBs. Defaults to 50 to stay within Free Tier limits (200GB total including boot volumes). | `number` | `50` | no |
| <a name="input_vpus_per_gb"></a> [vpus\_per\_gb](#input\_vpus\_per\_gb) | (Optional) Volume performance units per GB. Must be a multiple of 10 between 0 and 120. Values of 0 and 10 are included in the Always Free tier. Values of 20 (Higher Performance) and above may incur charges. | `number` | `10` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_backup_policy_assignment_id"></a> [backup\_policy\_assignment\_id](#output\_backup\_policy\_assignment\_id) | OCID of the volume backup policy assignment. Returns null when no backup\_policy\_id is provided. |
| <a name="output_volume_attachment_id"></a> [volume\_attachment\_id](#output\_volume\_attachment\_id) | OCID of the volume attachment. Returns null when no instance\_id is provided. |
| <a name="output_volume_id"></a> [volume\_id](#output\_volume\_id) | OCID of the block volume. |

<!-- END_TF_DOCS -->

# Changelog

## `v2.0.0` (2026-10-16)

- :twisted_rightwards_arrows:**[PR #55](https://github.com/langburd/terraform-oci-free-tier-modules/pull/55)** - feat!: require OCI provider v9
- chore(deps): update terraform oci to v9
- feat!: require OCI provider v9<br><br>Modules now require oracle/oci >= 9.0, < 10.0 (replaces Renovate's<br>"< 9.11", which dropped the lower bound). Examples use ~> 9.0.<br>The only v9 breaking change (removal of distributed_database) does<br>not affect any module.<br><br>BREAKING CHANGE: consumers must use oracle/oci v9.

<!-- techpivot/terraform-module-releaser:release-pr:1:langburd/terraform-oci-free-tier-modules#55 -->

## `v1.1.4` (2026-06-20)

- :twisted_rightwards_arrows:**[PR #52](https://github.com/langburd/terraform-oci-free-tier-modules/pull/52)** - fix: ignore OCI auto-applied Oracle-Tags defined_tags drift
- fix: ignore OCI auto-applied Oracle-Tags defined_tags drift<br><br>OCI automatically injects Oracle-Tags.CreatedBy and Oracle-Tags.CreatedOn<br>into every resource's defined_tags at creation time. Without ignore_changes,<br>every plan shows spurious in-place updates removing these tags.<br><br>Add lifecycle { ignore_changes = [defined_tags] } to all resources across<br>all 26 modules that accept defined_tags.

## `v1.1.3` (2026-04-05)

- :twisted_rightwards_arrows:**[PR #45](https://github.com/langburd/terraform-oci-free-tier-modules/pull/45)** - fix: resolve terraform plan errors (sensitive outputs, count, for_each)
- fix: resolve terraform plan errors across three examples<br><br>- Add sensitive = true to compute_public_ip output in free-tier-arm-server<br>  and free-tier-compute-stack, and to server_ip, agent_ips, kubeconfig_command<br>  in free-tier-k3s-cluster (all reference sensitive compute module outputs)<br>- Replace count = var.instance_id != null ? 1 : 0 in oci/block_volume with<br>  a static create_attachment boolean so the count is known at plan time;<br>  update callers and tests accordingly<br>- Replace for_each = toset(var.server_ips/agent_ips) in oci/k3s_cluster with<br>  index-keyed maps so for_each keys are known at plan time<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- Add validation to block_volume create_attachment variable and improve test coverage<br><br>- Add variable validation ensuring instance_id is provided when create_attachment is true<br>- Add test case to verify validation rejects create_attachment without instance_id<br>- Update test assertion message for clarity<br>- Add assertion in k3s_cluster test to verify playbook naming convention
- fix: normalize oke provider constraint, guard instance_id/create_attachment pairing, fix stale test message<br><br>- examples/free-tier-kubernetes-oke: change provider version from >= 8.0, < 9.0 to ~> 8.0 to match project convention for examples<br>- oci/block_volume: add reverse cross-variable validation so providing instance_id without create_attachment = true is an error, not a silent no-op<br>- oci/block_volume/tests: add rejection run for instance_id-without-create_attachment; fix stale error message referencing old instance_id-null logic<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

## `v1.1.2` (2026-04-05)

- :twisted_rightwards_arrows:**[PR #43](https://github.com/langburd/terraform-oci-free-tier-modules/pull/43)** - chore: add backup_policy_assignment_id output, strengthen OCID validation, expand block_volume tests
- chore: improve validation, add backup policy output, update documentation<br><br>- Add backup_policy_assignment_id output to block_volume module<br>- Strengthen OCID validation patterns and error messages in new-module skill<br>- Add validation tests for invalid backup_policy_id, kms_key_id, and empty availability_domain<br>- Expand test coverage for backup policy assignment creation scenarios<br>- Document version pinning for terraform-docs and tflint in README

## `v1.1.1` (2026-04-05)

- :twisted_rightwards_arrows:**[PR #42](https://github.com/langburd/terraform-oci-free-tier-modules/pull/42)** - chore: dev experience improvements, skill scaffolding, block_volume fix, README update
- chore: add dev experience skills, fix block_volume test, update README<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

## `v1.1.0` (2026-04-04)

- :twisted_rightwards_arrows:**[PR #37](https://github.com/langburd/terraform-oci-free-tier-modules/pull/37)** - security: implement 30-finding remediation plan across 14 OCI modules
- feat: constrain OCI provider version to >= 6.0, < 7.0 across all modules<br><br>Prevents consumers from accidentally pulling in breaking OCI provider v7 release.<br><br>Updated providers.tf in 22 modules:<br>- apm<br>- autonomous_database<br>- bastion<br>- block_volume<br>- budget<br>- certificates<br>- compute<br>- connector_hub<br>- email_delivery<br>- identity<br>- load_balancer<br>- logging<br>- monitoring<br>- mysql<br>- network_load_balancer<br>- nosql<br>- notifications<br>- object_storage<br>- subnet<br>- vault<br>- vcn<br>- vpn<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- feat(block_volume): add backup_policy_id and kms_key_id variables (CKV_OCI_2, CKV_OCI_3)<br><br>Expose optional paid-tier features so users can opt in while free-tier<br>users remain unaffected by the null defaults.<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- Bump Terraform requirement to >= 1.0 and OCI provider to >= 8.0<br><br>Relaxed minimum Terraform version from 1.6.4 to 1.0 across all modules and examples to improve compatibility. Updated OCI provider constraint from >= 6.0 to >= 8.0 (< 9.0 for modules, ~> 8.0 for examples) to align with latest provider capabilities. Updated README documentation to reflect new version requirements.

## `v1.0.0` (2026-04-04)

- :twisted_rightwards_arrows:**[PR #31](https://github.com/langburd/terraform-oci-free-tier-modules/pull/31)** - feat(phase1): add foundation modules — vcn, subnet, compute, block_volume, object_storage
- feat(block_volume): add block volume module with optional attachment<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(block_volume): add missing tests and clarify vpus description<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(phase1): address PR review findings<br><br>- oci/object_storage/variables.tf: add (Required)/(Optional)/(Updatable)<br>  annotations to all variable descriptions<br>- oci/vcn/outputs.tf: fix security_list_id description to reference<br>  default_security_list_id attribute, not vcn_id output<br>- oci/vcn/main.tf: fix nonexistent oci_core_security_list_management<br>  reference; move tags to end of oci_core_vcn resource block<br>- oci/vcn/README.md: same security list resource name fix<br>- oci/block_volume/variables.tf: fix contradictory vpus_per_gb error<br>  message ("above 20" -> "of 20 and above")<br>- oci/block_volume/README.md: same VPU threshold wording fix<br>- oci/compute/variables.tf: add sensitive = true to ssh_authorized_keys<br>- oci/compute/outputs.tf: clarify instance_public_ip null condition<br>- oci/compute/tests: add rejects_boot_volume_above_200 test<br>- oci/block_volume/tests: add rejects_invalid_compartment_id test<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>