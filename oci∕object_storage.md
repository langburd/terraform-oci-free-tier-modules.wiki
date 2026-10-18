# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_object_storage" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/object_storage/v2.1.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.9 |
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
| [oci_identity_policy.lifecycle](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/identity_policy) | resource |
| [oci_objectstorage_bucket.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/objectstorage_bucket) | resource |
| [oci_objectstorage_object_lifecycle_policy.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/objectstorage_object_lifecycle_policy) | resource |
| [oci_objectstorage_namespace.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/data-sources/objectstorage_namespace) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_allow_public_access"></a> [allow\_public\_access](#input\_allow\_public\_access) | (Optional) Safety guard: must be set to true before bucket\_access\_type can be set to ObjectRead or ObjectReadWithoutList. Defaults to false to prevent accidental public exposure. | `bool` | `false` | no |
| <a name="input_auto_tiering"></a> [auto\_tiering](#input\_auto\_tiering) | (Optional) (Updatable) Auto tiering status for the bucket. Supported values: Disabled, InfrequentAccess. | `string` | `"Disabled"` | no |
| <a name="input_bucket_access_type"></a> [bucket\_access\_type](#input\_bucket\_access\_type) | (Optional) (Updatable) Access type for the bucket. Supported values: NoPublicAccess, ObjectRead, ObjectReadWithoutList. Set allow\_public\_access = true before using ObjectRead or ObjectReadWithoutList. | `string` | `"NoPublicAccess"` | no |
| <a name="input_bucket_defined_tags"></a> [bucket\_defined\_tags](#input\_bucket\_defined\_tags) | (Optional) (Updatable) Defined tags for the bucket. | `map(string)` | `{}` | no |
| <a name="input_bucket_freeform_tags"></a> [bucket\_freeform\_tags](#input\_bucket\_freeform\_tags) | (Optional) (Updatable) Free-form tags for the bucket. | `map(string)` | `{}` | no |
| <a name="input_bucket_name"></a> [bucket\_name](#input\_bucket\_name) | (Required) Name of the object storage bucket. Only a-zA-Z0-9.\_- characters are allowed. | `string` | n/a | yes |
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | (Required) Compartment OCID where the bucket will be created. | `string` | n/a | yes |
| <a name="input_kms_key_id"></a> [kms\_key\_id](#input\_kms\_key\_id) | (Optional) The OCID of a KMS key for customer-managed encryption (CMK). Null uses Oracle-managed encryption. Note: CMK requires a paid OCI Vault -- free-tier users should leave this null. | `string` | `null` | no |
| <a name="input_object_events_enabled"></a> [object\_events\_enabled](#input\_object\_events\_enabled) | (Optional) (Updatable) Whether object-level events are emitted for this bucket. Defaults to true to enable audit trails. | `bool` | `true` | no |
| <a name="input_previous_version_retention_days"></a> [previous\_version\_retention\_days](#input\_previous\_version\_retention\_days) | (Optional) Delete non-current object versions this many days after they stop being current. Creates a lifecycle policy plus the IAM policy the regional Object Storage service needs to run it (requires region). Only takes effect on a bucket with versioning enabled. Null disables both. | `number` | `null` | no |
| <a name="input_region"></a> [region](#input\_region) | (Optional) Region identifier of the bucket (e.g. il-jerusalem-1). Required with previous\_version\_retention\_days, to grant the regional Object Storage service access. | `string` | `null` | no |
| <a name="input_storage_tier"></a> [storage\_tier](#input\_storage\_tier) | (Optional) Storage tier for the bucket. Supported values: Standard, Archive. NOTE: This attribute is immutable after bucket creation. | `string` | `"Standard"` | no |
| <a name="input_versioning"></a> [versioning](#input\_versioning) | (Optional) (Updatable) Versioning state for the bucket. Defaults to Enabled for data protection. Supported values: Enabled, Suspended, Disabled. | `string` | `"Enabled"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_bucket_id"></a> [bucket\_id](#output\_bucket\_id) | Bucket ID of the object storage bucket. |
| <a name="output_bucket_name"></a> [bucket\_name](#output\_bucket\_name) | Name of the object storage bucket. |
| <a name="output_bucket_namespace"></a> [bucket\_namespace](#output\_bucket\_namespace) | Object storage namespace for the bucket. |

<!-- END_TF_DOCS -->

# Changelog

## `v2.1.0` (2026-10-18)

- :twisted_rightwards_arrows:**[PR #57](https://github.com/langburd/terraform-oci-free-tier-modules/pull/57)** - feat: MySQL, Object Storage, S3 access user and vault secrets modules for Vaultwarden
- feat(object_storage): add previous-version lifecycle rule<br><br>previous_version_retention_days deletes non-current object versions after N days.<br>It also creates the bucket-scoped IAM policy the regional Object Storage service<br>needs to run lifecycle rules (region input); without it OCI never applies them.
- fix: address code review findings<br><br>- oci/mysql/outputs.tf:18 mark mysql_hostname output sensitive, matching sibling endpoint outputs<br>- oci/object_storage/variables.tf:102 add upper bound (36500) to previous_version_retention_days and drop redundant coalesce<br>- oci/object_storage/main.tf:58 use var.region directly in lifecycle service policy (validation guarantees it is set)<br>- oci/object_storage/tests: add rejects_retention_days_out_of_range and rejects_invalid_region runs<br>- oci/s3_access_user/variables.tf:1 declare compartment_id before tenancy_id per variable ordering convention<br>- oci/s3_access_user/tests: run policy_is_scoped_to_buckets at plan with group id override; add custom_inputs_are_passed_through run<br>- oci/vault_secrets/tests: add rejects_invalid_compartment_ocid and rejects_invalid_key_ocid runs
- fix: address code review findings<br><br>- oci/s3_access_user/main.tf:19 restrict user to customer secret keys via capabilities management<br>- oci/s3_access_user/README.md document key rotation and disabled credential types<br>- oci/object_storage/variables.tf:116 accept gov and other multi-segment region identifiers<br>- oci/object_storage/variables.tf:98 note lifecycle rule needs bucket versioning<br>- oci/mysql/outputs.tf:20 soften mysql_hostname description until verified live<br>- oci/mysql/tests/mysql.tftest.hcl:30 drop stray blank line

<!-- techpivot/terraform-module-releaser:release-pr:1:langburd/terraform-oci-free-tier-modules#57 -->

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
- fix(object_storage): apply security remediations for CKV_OCI_7/8/9 and H-1/I-2<br><br>- Default object_events_enabled to true (CKV_OCI_7) for audit trails<br>- Default versioning to Enabled (CKV_OCI_8/M-6) for data protection<br>- Add allow_public_access guard variable with cross-variable validation on bucket_access_type (H-1)<br>- Add kms_key_id variable with OCID validation (CKV_OCI_9)<br>- Add retention rule irreversibility warning comment (I-2)<br>- Update tests: fix default assertions, add allow_public_access to public_read run, add rejection run for public access without guard<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- Bump Terraform requirement to >= 1.0 and OCI provider to >= 8.0<br><br>Relaxed minimum Terraform version from 1.6.4 to 1.0 across all modules and examples to improve compatibility. Updated OCI provider constraint from >= 6.0 to >= 8.0 (< 9.0 for modules, ~> 8.0 for examples) to align with latest provider capabilities. Updated README documentation to reflect new version requirements.
- fix: address PR review comments from security remediation review<br><br>- README.md: update OCI provider minimum version to >= 8.0<br>- oci/certificates/providers.tf: bump required_version to >= 1.5<br>  (plantimestamp() was introduced in Terraform 1.5)<br>- oci/object_storage/providers.tf: bump required_version to >= 1.9<br>  (cross-variable validation blocks require Terraform 1.9)<br>- oci/bastion/variables.tf: remove default = [] from<br>  client_cidr_block_allow_list so the variable is genuinely required<br>  rather than having a default that always fails validation<br>- module READMEs: regenerated by terraform-docs<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

## `v1.0.0` (2026-04-04)

- :twisted_rightwards_arrows:**[PR #31](https://github.com/langburd/terraform-oci-free-tier-modules/pull/31)** - feat(phase1): add foundation modules — vcn, subnet, compute, block_volume, object_storage
- feat(object_storage): add object storage bucket module<br><br>Implements oci/object_storage module with namespace data source, bucket resource,<br>variable validations, and 6 tftest.hcl tests covering defaults, access types,<br>storage tiers, versioning, and rejection of invalid inputs.<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(phase1): address PR review findings<br><br>- oci/object_storage/variables.tf: add (Required)/(Optional)/(Updatable)<br>  annotations to all variable descriptions<br>- oci/vcn/outputs.tf: fix security_list_id description to reference<br>  default_security_list_id attribute, not vcn_id output<br>- oci/vcn/main.tf: fix nonexistent oci_core_security_list_management<br>  reference; move tags to end of oci_core_vcn resource block<br>- oci/vcn/README.md: same security list resource name fix<br>- oci/block_volume/variables.tf: fix contradictory vpus_per_gb error<br>  message ("above 20" -> "of 20 and above")<br>- oci/block_volume/README.md: same VPU threshold wording fix<br>- oci/compute/variables.tf: add sensitive = true to ssh_authorized_keys<br>- oci/compute/outputs.tf: clarify instance_public_ip null condition<br>- oci/compute/tests: add rejects_boot_volume_above_200 test<br>- oci/block_volume/tests: add rejects_invalid_compartment_id test<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>