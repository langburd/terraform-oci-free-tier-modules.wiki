# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_bastion" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/bastion/v2.0.0"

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
| [oci_bastion_bastion.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/bastion_bastion) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_bastion_defined_tags"></a> [bastion\_defined\_tags](#input\_bastion\_defined\_tags) | (Optional) Defined tags for the bastion. | `map(string)` | `{}` | no |
| <a name="input_bastion_freeform_tags"></a> [bastion\_freeform\_tags](#input\_bastion\_freeform\_tags) | (Optional) Free-form tags for the bastion. | `map(string)` | `{}` | no |
| <a name="input_bastion_name"></a> [bastion\_name](#input\_bastion\_name) | (Required) Name of the bastion. Must be alphanumeric. | `string` | n/a | yes |
| <a name="input_bastion_type"></a> [bastion\_type](#input\_bastion\_type) | (Optional) Type of the bastion. Supported values: STANDARD. | `string` | `"STANDARD"` | no |
| <a name="input_client_cidr_block_allow_list"></a> [client\_cidr\_block\_allow\_list](#input\_client\_cidr\_block\_allow\_list) | (Required) List of CIDR blocks allowed to connect to the bastion. Must not be empty -- callers must provide at least one explicit CIDR. Using 0.0.0.0/0 exposes the bastion to all internet traffic. | `list(string)` | n/a | yes |
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | (Required) OCID of the compartment in which to create the bastion. | `string` | n/a | yes |
| <a name="input_max_session_ttl_in_seconds"></a> [max\_session\_ttl\_in\_seconds](#input\_max\_session\_ttl\_in\_seconds) | (Optional) Maximum session TTL in seconds. Defaults to 1800 (30 minutes) for security. Valid range: 1800-10800. Increase to 10800 (3 hours) only if your workflow requires longer sessions. | `number` | `1800` | no |
| <a name="input_target_subnet_id"></a> [target\_subnet\_id](#input\_target\_subnet\_id) | (Required) OCID of the subnet that the bastion connects to. | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_bastion_id"></a> [bastion\_id](#output\_bastion\_id) | OCID of the bastion. |
| <a name="output_bastion_name"></a> [bastion\_name](#output\_bastion\_name) | Name of the bastion. |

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
- fix(bastion): enforce explicit CIDRs and reduce default session TTL<br><br>Removes the open 0.0.0.0/0 CIDR default (C-1) by requiring callers to supply<br>at least one explicit CIDR block, and lowers max_session_ttl_in_seconds default<br>from 10800 to 1800 (M-3). Adds rejection test for empty CIDR list and a<br>custom-inputs test for multiple CIDRs (M-9).<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- Bump Terraform requirement to >= 1.0 and OCI provider to >= 8.0<br><br>Relaxed minimum Terraform version from 1.6.4 to 1.0 across all modules and examples to improve compatibility. Updated OCI provider constraint from >= 6.0 to >= 8.0 (< 9.0 for modules, ~> 8.0 for examples) to align with latest provider capabilities. Updated README documentation to reflect new version requirements.
- fix: address PR review comments from security remediation review<br><br>- README.md: update OCI provider minimum version to >= 8.0<br>- oci/certificates/providers.tf: bump required_version to >= 1.5<br>  (plantimestamp() was introduced in Terraform 1.5)<br>- oci/object_storage/providers.tf: bump required_version to >= 1.9<br>  (cross-variable validation blocks require Terraform 1.9)<br>- oci/bastion/variables.tf: remove default = [] from<br>  client_cidr_block_allow_list so the variable is genuinely required<br>  rather than having a default that always fails validation<br>- module READMEs: regenerated by terraform-docs<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

## `v1.0.0` (2026-04-04)

- :twisted_rightwards_arrows:**[PR #34](https://github.com/langburd/terraform-oci-free-tier-modules/pull/34)** - feat(phase3): add networking, security, and bastion modules
- feat(bastion): add bastion service module<br><br>Adds oci/bastion module creating an OCI Bastion (STANDARD type). README<br>notes the bastion must be in a public subnet with an Internet Gateway.<br>Includes plan-mode tests for defaults, custom TTL, TTL range validation<br>(1800-10800), and OCID rejection.<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>