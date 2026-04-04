# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_object_storage" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/object_storage/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.6.4 |
| <a name="requirement_oci"></a> [oci](#requirement\_oci) | >= 6.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_oci"></a> [oci](#provider\_oci) | >= 6.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [oci_objectstorage_bucket.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/objectstorage_bucket) | resource |
| [oci_objectstorage_namespace.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/data-sources/objectstorage_namespace) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_bucket_name"></a> [bucket\_name](#input\_bucket\_name) | (Required) Name of the object storage bucket. Only a-zA-Z0-9.\_- characters are allowed. | `string` | n/a | yes |
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | (Required) Compartment OCID where the bucket will be created. | `string` | n/a | yes |
| <a name="input_auto_tiering"></a> [auto\_tiering](#input\_auto\_tiering) | (Optional) (Updatable) Auto tiering status for the bucket. Supported values: Disabled, InfrequentAccess. | `string` | `"Disabled"` | no |
| <a name="input_bucket_access_type"></a> [bucket\_access\_type](#input\_bucket\_access\_type) | (Optional) (Updatable) Access type for the bucket. Supported values: NoPublicAccess, ObjectRead, ObjectReadWithoutList. | `string` | `"NoPublicAccess"` | no |
| <a name="input_bucket_defined_tags"></a> [bucket\_defined\_tags](#input\_bucket\_defined\_tags) | (Optional) (Updatable) Defined tags for the bucket. | `map(string)` | `{}` | no |
| <a name="input_bucket_freeform_tags"></a> [bucket\_freeform\_tags](#input\_bucket\_freeform\_tags) | (Optional) (Updatable) Free-form tags for the bucket. | `map(string)` | `{}` | no |
| <a name="input_object_events_enabled"></a> [object\_events\_enabled](#input\_object\_events\_enabled) | (Optional) (Updatable) Whether object-level events are emitted for this bucket. | `bool` | `false` | no |
| <a name="input_storage_tier"></a> [storage\_tier](#input\_storage\_tier) | (Optional) Storage tier for the bucket. Supported values: Standard, Archive. NOTE: This attribute is immutable after bucket creation. | `string` | `"Standard"` | no |
| <a name="input_versioning"></a> [versioning](#input\_versioning) | (Optional) (Updatable) Versioning state for the bucket. Supported values: Enabled, Suspended, Disabled. | `string` | `"Disabled"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_bucket_id"></a> [bucket\_id](#output\_bucket\_id) | Bucket ID of the object storage bucket. |
| <a name="output_bucket_name"></a> [bucket\_name](#output\_bucket\_name) | Name of the object storage bucket. |
| <a name="output_bucket_namespace"></a> [bucket\_namespace](#output\_bucket\_namespace) | Object storage namespace for the bucket. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-04-04)

- :twisted_rightwards_arrows:**[PR #31](https://github.com/langburd/terraform-oci-free-tier-modules/pull/31)** - feat(phase1): add foundation modules — vcn, subnet, compute, block_volume, object_storage
- feat(object_storage): add object storage bucket module<br><br>Implements oci/object_storage module with namespace data source, bucket resource,<br>variable validations, and 6 tftest.hcl tests covering defaults, access types,<br>storage tiers, versioning, and rejection of invalid inputs.<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(phase1): address PR review findings<br><br>- oci/object_storage/variables.tf: add (Required)/(Optional)/(Updatable)<br>  annotations to all variable descriptions<br>- oci/vcn/outputs.tf: fix security_list_id description to reference<br>  default_security_list_id attribute, not vcn_id output<br>- oci/vcn/main.tf: fix nonexistent oci_core_security_list_management<br>  reference; move tags to end of oci_core_vcn resource block<br>- oci/vcn/README.md: same security list resource name fix<br>- oci/block_volume/variables.tf: fix contradictory vpus_per_gb error<br>  message ("above 20" -> "of 20 and above")<br>- oci/block_volume/README.md: same VPU threshold wording fix<br>- oci/compute/variables.tf: add sensitive = true to ssh_authorized_keys<br>- oci/compute/outputs.tf: clarify instance_public_ip null condition<br>- oci/compute/tests: add rejects_boot_volume_above_200 test<br>- oci/block_volume/tests: add rejects_invalid_compartment_id test<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>