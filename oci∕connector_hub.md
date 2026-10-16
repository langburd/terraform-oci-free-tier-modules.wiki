# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_connector_hub" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/connector_hub/v2.0.0"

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
| [oci_sch_service_connector.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/sch_service_connector) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | (Required) The OCID of the compartment containing the service connector. | `string` | n/a | yes |
| <a name="input_connector_defined_tags"></a> [connector\_defined\_tags](#input\_connector\_defined\_tags) | Defined tags for the service connector resource. | `map(string)` | `{}` | no |
| <a name="input_connector_description"></a> [connector\_description](#input\_connector\_description) | (Optional) (Updatable) The description of the service connector. | `string` | `null` | no |
| <a name="input_connector_display_name"></a> [connector\_display\_name](#input\_connector\_display\_name) | (Optional) (Updatable) A user-friendly name for the service connector. | `string` | `"service-connector"` | no |
| <a name="input_connector_freeform_tags"></a> [connector\_freeform\_tags](#input\_connector\_freeform\_tags) | Free-form tags for the service connector resource. | `map(string)` | `{}` | no |
| <a name="input_connector_state"></a> [connector\_state](#input\_connector\_state) | (Optional) (Updatable) The target state for the service connector. Valid values: ACTIVE, INACTIVE. | `string` | `"ACTIVE"` | no |
| <a name="input_source_kind"></a> [source\_kind](#input\_source\_kind) | (Required) The type of source for the service connector. Valid values: logging, monitoring, streaming. | `string` | n/a | yes |
| <a name="input_source_log_sources"></a> [source\_log\_sources](#input\_source\_log\_sources) | (Optional) List of log sources for logging source kind. Each entry specifies compartment\_id and optionally log\_group\_id and log\_id. | <pre>list(object({<br/>    compartment_id = string<br/>    log_group_id   = optional(string)<br/>    log_id         = optional(string)<br/>  }))</pre> | `[]` | no |
| <a name="input_target_kind"></a> [target\_kind](#input\_target\_kind) | (Required) The type of target for the service connector. Valid values: objectStorage, notifications, streaming, monitoring, functions, loggingAnalytics. | `string` | n/a | yes |
| <a name="input_target_object_storage_bucket"></a> [target\_object\_storage\_bucket](#input\_target\_object\_storage\_bucket) | (Optional) The target object storage bucket name. Required when target\_kind is objectStorage. | `string` | `null` | no |
| <a name="input_target_object_storage_namespace"></a> [target\_object\_storage\_namespace](#input\_target\_object\_storage\_namespace) | (Optional) The target object storage namespace. Required when target\_kind is objectStorage. | `string` | `null` | no |
| <a name="input_target_topic_id"></a> [target\_topic\_id](#input\_target\_topic\_id) | (Optional) The OCID of the target notifications topic. Required when target\_kind is notifications. | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_connector_state"></a> [connector\_state](#output\_connector\_state) | The current lifecycle state of the service connector. |
| <a name="output_service_connector_id"></a> [service\_connector\_id](#output\_service\_connector\_id) | OCID of the service connector. |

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
- Bump Terraform requirement to >= 1.0 and OCI provider to >= 8.0<br><br>Relaxed minimum Terraform version from 1.6.4 to 1.0 across all modules and examples to improve compatibility. Updated OCI provider constraint from >= 6.0 to >= 8.0 (< 9.0 for modules, ~> 8.0 for examples) to align with latest provider capabilities. Updated README documentation to reflect new version requirements.

## `v1.0.0` (2026-04-04)

- :twisted_rightwards_arrows:**[PR #35](https://github.com/langburd/terraform-oci-free-tier-modules/pull/35)** - feat(phase4): add observability and VPN modules
- feat(connector_hub): add service connector module<br><br>Adds oci/connector_hub module for OCI Service Connector Hub with dynamic<br>source/target blocks, source_kind and target_kind validation, and 4 test<br>scenarios.<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(phase4): address review comments — add validations and rejection tests<br><br>- monitoring: add OCID validation for destinations list + rejection test<br>- logging: add log_type enum validation (CUSTOM|SERVICE|AUDIT) + rejection test<br>- vpn: add CIDR validation for static_routes + rejection test<br>- vpn: add drg_attachment_display_name variable, fix attachment display_name<br>- connector_hub: add OCID validation for target_topic_id<br>- connector_hub: add rejects_invalid_target_kind test<br>- email_delivery: add dkim_name format validation (alphanumeric+hyphens, max 36)<br><br>Co-Authored-By: Claude Sonnet <noreply@anthropic.com>