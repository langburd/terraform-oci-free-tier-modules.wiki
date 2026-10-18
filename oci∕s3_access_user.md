# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_s3_access_user" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/s3_access_user/v1.0.0"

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
| [oci_identity_customer_secret_key.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/identity_customer_secret_key) | resource |
| [oci_identity_group.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/identity_group) | resource |
| [oci_identity_policy.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/identity_policy) | resource |
| [oci_identity_user.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/identity_user) | resource |
| [oci_identity_user_capabilities_management.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/identity_user_capabilities_management) | resource |
| [oci_identity_user_group_membership.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/identity_user_group_membership) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_bucket_names"></a> [bucket\_names](#input\_bucket\_names) | (Required) Buckets the key may read and write objects in. | `list(string)` | n/a | yes |
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | (Required) OCID of the compartment holding the buckets. The access policy is created there. | `string` | n/a | yes |
| <a name="input_defined_tags"></a> [defined\_tags](#input\_defined\_tags) | (Optional) (Updatable) Defined tags for the user, group and policy. | `map(string)` | `{}` | no |
| <a name="input_description"></a> [description](#input\_description) | (Optional) Description for the IAM user, group and policy. | `string` | `"S3-compatible access to selected Object Storage buckets."` | no |
| <a name="input_email"></a> [email](#input\_email) | (Optional) Email address of the IAM user. Some identity-domain tenancies require one. | `string` | `null` | no |
| <a name="input_freeform_tags"></a> [freeform\_tags](#input\_freeform\_tags) | (Optional) (Updatable) Free-form tags for the user, group and policy. | `map(string)` | `{}` | no |
| <a name="input_name"></a> [name](#input\_name) | (Required) Name of the IAM user, group, policy and customer secret key. Must be unique in the tenancy. | `string` | n/a | yes |
| <a name="input_tenancy_id"></a> [tenancy\_id](#input\_tenancy\_id) | (Required) OCID of the tenancy, where the IAM user and group are created. | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_access_key_id"></a> [access\_key\_id](#output\_access\_key\_id) | S3-compatible access key ID. |
| <a name="output_group_id"></a> [group\_id](#output\_group\_id) | OCID of the IAM group. |
| <a name="output_secret_access_key"></a> [secret\_access\_key](#output\_secret\_access\_key) | S3-compatible secret access key. Only available at creation time. |
| <a name="output_user_id"></a> [user\_id](#output\_user\_id) | OCID of the IAM user. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-10-18)

- :twisted_rightwards_arrows:**[PR #57](https://github.com/langburd/terraform-oci-free-tier-modules/pull/57)** - feat: MySQL, Object Storage, S3 access user and vault secrets modules for Vaultwarden
- feat(s3_access_user): add module for bucket-scoped S3-compatible access keys<br><br>IAM user + group + membership, a policy limited to read buckets / manage objects on<br>the listed buckets, and a Customer Secret Key exposed as access/secret key outputs.
- fix: address code review findings<br><br>- oci/mysql/outputs.tf:18 mark mysql_hostname output sensitive, matching sibling endpoint outputs<br>- oci/object_storage/variables.tf:102 add upper bound (36500) to previous_version_retention_days and drop redundant coalesce<br>- oci/object_storage/main.tf:58 use var.region directly in lifecycle service policy (validation guarantees it is set)<br>- oci/object_storage/tests: add rejects_retention_days_out_of_range and rejects_invalid_region runs<br>- oci/s3_access_user/variables.tf:1 declare compartment_id before tenancy_id per variable ordering convention<br>- oci/s3_access_user/tests: run policy_is_scoped_to_buckets at plan with group id override; add custom_inputs_are_passed_through run<br>- oci/vault_secrets/tests: add rejects_invalid_compartment_ocid and rejects_invalid_key_ocid runs
- fix: address code review findings<br><br>- oci/s3_access_user/main.tf:19 restrict user to customer secret keys via capabilities management<br>- oci/s3_access_user/README.md document key rotation and disabled credential types<br>- oci/object_storage/variables.tf:116 accept gov and other multi-segment region identifiers<br>- oci/object_storage/variables.tf:98 note lifecycle rule needs bucket versioning<br>- oci/mysql/outputs.tf:20 soften mysql_hostname description until verified live<br>- oci/mysql/tests/mysql.tftest.hcl:30 drop stray blank line

<!-- techpivot/terraform-module-releaser:release-pr:1:langburd/terraform-oci-free-tier-modules#57 -->