# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_vault_secrets" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/vault_secrets/v1.0.0"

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
| [oci_vault_secret.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/vault_secret) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | (Required) OCID of the compartment where the secrets are created. | `string` | n/a | yes |
| <a name="input_defined_tags"></a> [defined\_tags](#input\_defined\_tags) | (Optional) (Updatable) Defined tags for the secrets. | `map(string)` | `{}` | no |
| <a name="input_freeform_tags"></a> [freeform\_tags](#input\_freeform\_tags) | (Optional) (Updatable) Free-form tags for the secrets. | `map(string)` | `{}` | no |
| <a name="input_key_id"></a> [key\_id](#input\_key\_id) | (Required) OCID of the master encryption key used to encrypt the secrets. | `string` | n/a | yes |
| <a name="input_secrets"></a> [secrets](#input\_secrets) | (Required) Secrets to create, keyed by secret name. content is the plain-text value (base64-encoded by the module); a change creates a new secret version. | <pre>map(object({<br/>    content     = string<br/>    description = optional(string)<br/>  }))</pre> | n/a | yes |
| <a name="input_vault_id"></a> [vault\_id](#input\_vault\_id) | (Required) OCID of the vault holding the secrets. | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_secret_ids"></a> [secret\_ids](#output\_secret\_ids) | Map of secret name to secret OCID. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-10-18)

- :twisted_rightwards_arrows:**[PR #57](https://github.com/langburd/terraform-oci-free-tier-modules/pull/57)** - feat: MySQL, Object Storage, S3 access user and vault secrets modules for Vaultwarden
- feat(vault_secrets): add module creating vault secrets from a map<br><br>One oci_vault_secret per map entry; names stay visible, contents are sensitive and<br>base64-encoded by the module.
- fix(vault_secrets): accept vault and key OCIDs with a vault segment<br><br>Vault and KMS key OCIDs look like ocid1.vault.oc1.<region>.<vault>.<unique>; the<br>four-segment OCID regex rejected them. Found by planning the real consumer.

<!-- techpivot/terraform-module-releaser:release-pr:1:langburd/terraform-oci-free-tier-modules#57 -->