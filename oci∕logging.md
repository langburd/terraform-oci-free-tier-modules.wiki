# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_logging" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/logging/v2.0.0"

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
| [oci_logging_log.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/logging_log) | resource |
| [oci_logging_log_group.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/logging_log_group) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | (Required) The OCID of the compartment containing the logging resources. | `string` | n/a | yes |
| <a name="input_log_group_display_name"></a> [log\_group\_display\_name](#input\_log\_group\_display\_name) | (Optional) (Updatable) The display name of the log group. | `string` | `"log-group"` | no |
| <a name="input_logging_defined_tags"></a> [logging\_defined\_tags](#input\_logging\_defined\_tags) | Defined tags for the logging resources. | `map(string)` | `{}` | no |
| <a name="input_logging_freeform_tags"></a> [logging\_freeform\_tags](#input\_logging\_freeform\_tags) | Free-form tags for the logging resources. | `map(string)` | `{}` | no |
| <a name="input_logs"></a> [logs](#input\_logs) | (Optional) Map of logs to create. Keys are used as display names. Use log\_type 'SERVICE' for service logs or 'CUSTOM' for custom logs. Note: AUDIT logs are managed at the tenancy level through OCI Audit settings and should NOT be created here -- use this module for SERVICE and CUSTOM log types only. | <pre>map(object({<br/>    log_type           = string<br/>    source_service     = optional(string)<br/>    source_resource    = optional(string)<br/>    source_category    = optional(string)<br/>    is_enabled         = optional(bool, true)<br/>    retention_duration = optional(number, 30)<br/>  }))</pre> | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_log_group_id"></a> [log\_group\_id](#output\_log\_group\_id) | OCID of the log group. |
| <a name="output_log_ids"></a> [log\_ids](#output\_log\_ids) | Map of log display names to their OCIDs. |

<!-- END_TF_DOCS -->

# Changelog

## `v2.0.0` (2026-10-16)

- :twisted_rightwards_arrows:**[PR #55](https://github.com/langburd/terraform-oci-free-tier-modules/pull/55)** - feat!: require OCI provider v9
- chore(deps): update terraform oci to v9
- feat!: require OCI provider v9<br><br>Modules now require oracle/oci >= 9.0, < 10.0 (replaces Renovate's<br>"< 9.11", which dropped the lower bound). Examples use ~> 9.0.<br>The only v9 breaking change (removal of distributed_database) does<br>not affect any module.<br><br>BREAKING CHANGE: consumers must use oracle/oci v9.

<!-- techpivot/terraform-module-releaser:release-pr:1:langburd/terraform-oci-free-tier-modules#55 -->

## `v1.0.1` (2026-06-20)

- :twisted_rightwards_arrows:**[PR #52](https://github.com/langburd/terraform-oci-free-tier-modules/pull/52)** - fix: ignore OCI auto-applied Oracle-Tags defined_tags drift
- fix: ignore OCI auto-applied Oracle-Tags defined_tags drift<br><br>OCI automatically injects Oracle-Tags.CreatedBy and Oracle-Tags.CreatedOn<br>into every resource's defined_tags at creation time. Without ignore_changes,<br>every plan shows spurious in-place updates removing these tags.<br><br>Add lifecycle { ignore_changes = [defined_tags] } to all resources across<br>all 26 modules that accept defined_tags.

## `v1.0.0` (2026-04-04)

- :twisted_rightwards_arrows:**[PR #37](https://github.com/langburd/terraform-oci-free-tier-modules/pull/37)** - security: implement 30-finding remediation plan across 14 OCI modules
- feat: constrain OCI provider version to >= 6.0, < 7.0 across all modules<br><br>Prevents consumers from accidentally pulling in breaking OCI provider v7 release.<br><br>Updated providers.tf in 22 modules:<br>- apm<br>- autonomous_database<br>- bastion<br>- block_volume<br>- budget<br>- certificates<br>- compute<br>- connector_hub<br>- email_delivery<br>- identity<br>- load_balancer<br>- logging<br>- monitoring<br>- mysql<br>- network_load_balancer<br>- nosql<br>- notifications<br>- object_storage<br>- subnet<br>- vault<br>- vcn<br>- vpn<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(observability): add validations and clarify AUDIT log guidance (H-7, I-3, L-1)<br><br>- logging: update `logs` variable description to warn that AUDIT log type should not be created here<br>- notifications: add `contains()` validation on `subscriptions.protocol` with rejection test<br>- budget: add email format validation on `alert_recipients` with rejection test<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- Bump Terraform requirement to >= 1.0 and OCI provider to >= 8.0<br><br>Relaxed minimum Terraform version from 1.6.4 to 1.0 across all modules and examples to improve compatibility. Updated OCI provider constraint from >= 6.0 to >= 8.0 (< 9.0 for modules, ~> 8.0 for examples) to align with latest provider capabilities. Updated README documentation to reflect new version requirements.