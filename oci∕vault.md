# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_vault" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/vault/v2.0.0"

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
| [oci_kms_key.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/kms_key) | resource |
| [oci_kms_vault.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/kms_vault) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | (Required) OCID of the compartment in which to create the vault. | `string` | n/a | yes |
| <a name="input_create_key"></a> [create\_key](#input\_create\_key) | (Optional) Whether to create a KMS key in the vault. | `bool` | `true` | no |
| <a name="input_key_algorithm"></a> [key\_algorithm](#input\_key\_algorithm) | (Optional) Algorithm for the KMS key. Supported values: AES, RSA, ECDSA. | `string` | `"AES"` | no |
| <a name="input_key_display_name"></a> [key\_display\_name](#input\_key\_display\_name) | (Optional) Display name for the KMS key. | `string` | `"key"` | no |
| <a name="input_key_length"></a> [key\_length](#input\_key\_length) | (Optional) Key length in bytes. For AES: 16, 24, or 32. For RSA: 256, 384, or 512. For ECDSA: 32, 48, or 66. | `number` | `32` | no |
| <a name="input_key_protection_mode"></a> [key\_protection\_mode](#input\_key\_protection\_mode) | (Optional) Protection mode for the key. SOFTWARE (default) is free and suitable for development. HSM (hardware security module) is recommended for production workloads handling sensitive data, but incurs cost and limits key version counts. | `string` | `"SOFTWARE"` | no |
| <a name="input_vault_defined_tags"></a> [vault\_defined\_tags](#input\_vault\_defined\_tags) | (Optional) Defined tags for the vault and key. | `map(string)` | `{}` | no |
| <a name="input_vault_display_name"></a> [vault\_display\_name](#input\_vault\_display\_name) | (Optional) Display name for the vault. | `string` | `"vault"` | no |
| <a name="input_vault_freeform_tags"></a> [vault\_freeform\_tags](#input\_vault\_freeform\_tags) | (Optional) Free-form tags for the vault and key. | `map(string)` | `{}` | no |
| <a name="input_vault_type"></a> [vault\_type](#input\_vault\_type) | (Optional) Type of vault. DEFAULT is free tier. WARNING: VIRTUAL\_PRIVATE vault type incurs cost and cannot be changed after creation. | `string` | `"DEFAULT"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_key_id"></a> [key\_id](#output\_key\_id) | OCID of the KMS key. Returns null when create\_key is false. |
| <a name="output_vault_crypto_endpoint"></a> [vault\_crypto\_endpoint](#output\_vault\_crypto\_endpoint) | Crypto endpoint of the vault for encryption/decryption operations. |
| <a name="output_vault_id"></a> [vault\_id](#output\_vault\_id) | OCID of the vault. |
| <a name="output_vault_management_endpoint"></a> [vault\_management\_endpoint](#output\_vault\_management\_endpoint) | Management endpoint of the vault for key management operations. |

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
- docs(vault): warn that HSM is recommended for production<br><br>Update key_protection_mode variable description to clarify that:<br>- SOFTWARE (default) is free and suitable for development<br>- HSM is recommended for production but incurs cost and limits key version counts<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- Bump Terraform requirement to >= 1.0 and OCI provider to >= 8.0<br><br>Relaxed minimum Terraform version from 1.6.4 to 1.0 across all modules and examples to improve compatibility. Updated OCI provider constraint from >= 6.0 to >= 8.0 (< 9.0 for modules, ~> 8.0 for examples) to align with latest provider capabilities. Updated README documentation to reflect new version requirements.

## `v1.0.0` (2026-04-04)

- :twisted_rightwards_arrows:**[PR #34](https://github.com/langburd/terraform-oci-free-tier-modules/pull/34)** - feat(phase3): add networking, security, and bastion modules
- feat(vault): add KMS vault and key module<br><br>Adds oci/vault module creating an OCI KMS Vault (DEFAULT type for free<br>tier) with optional SOFTWARE-protected key. Warns in README that<br>VIRTUAL_PRIVATE vault type incurs cost. Includes plan-mode tests for<br>defaults, key creation toggle, HSM mode, algorithm validation, and OCID<br>rejection.<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(phase3): address review comments — add validations and tests<br><br>- vault: add vault_type validation (DEFAULT|VIRTUAL_PRIVATE) + rejection test<br>- certificates: add ca_config_type and certificate_config_type validations<br>- certificates: add cross-variable guard for certificate_common_name<br>- certificates: add 3 rejection test cases<br>- load_balancer: add listener_protocol validation (HTTP|HTTPS|TCP|UDP)<br>- load_balancer: add bandwidth assertions in defaults test<br>- network_load_balancer: add listener_protocol validation (TCP|UDP|TCP_AND_UDP|ANY)<br>- network_load_balancer: add rejects_invalid_policy test<br><br>Co-Authored-By: Claude Sonnet <noreply@anthropic.com>