# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_notifications" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/notifications/v2.0.0"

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
| [oci_ons_notification_topic.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/ons_notification_topic) | resource |
| [oci_ons_subscription.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/ons_subscription) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | (Required) The OCID of the compartment where the notification topic will be created. | `string` | n/a | yes |
| <a name="input_notifications_defined_tags"></a> [notifications\_defined\_tags](#input\_notifications\_defined\_tags) | (Optional) (Updatable) Defined tags for the notification topic resource. | `map(string)` | `{}` | no |
| <a name="input_notifications_freeform_tags"></a> [notifications\_freeform\_tags](#input\_notifications\_freeform\_tags) | (Optional) (Updatable) Free-form tags for the notification topic resource. | `map(string)` | `{}` | no |
| <a name="input_subscriptions"></a> [subscriptions](#input\_subscriptions) | (Optional) A map of subscriptions to create on the topic. Each subscription requires a protocol and endpoint. Supported protocols: EMAIL, HTTPS, SLACK, PAGERDUTY, GFC. | <pre>map(object({<br/>    protocol = string<br/>    endpoint = string<br/>  }))</pre> | `{}` | no |
| <a name="input_topic_description"></a> [topic\_description](#input\_topic\_description) | (Optional) (Updatable) The description of the topic. | `string` | `null` | no |
| <a name="input_topic_name"></a> [topic\_name](#input\_topic\_name) | (Required) The name of the topic. Topic names must be unique across the entire tenancy. | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_subscription_ids"></a> [subscription\_ids](#output\_subscription\_ids) | A map of subscription keys to their OCIDs. |
| <a name="output_topic_arn"></a> [topic\_arn](#output\_topic\_arn) | The API endpoint (topic ARN) of the notification topic. |
| <a name="output_topic_id"></a> [topic\_id](#output\_topic\_id) | OCID of the notification topic resource. |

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
- fix(observability): add validations and clarify AUDIT log guidance (H-7, I-3, L-1)<br><br>- logging: update `logs` variable description to warn that AUDIT log type should not be created here<br>- notifications: add `contains()` validation on `subscriptions.protocol` with rejection test<br>- budget: add email format validation on `alert_recipients` with rejection test<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- Bump Terraform requirement to >= 1.0 and OCI provider to >= 8.0<br><br>Relaxed minimum Terraform version from 1.6.4 to 1.0 across all modules and examples to improve compatibility. Updated OCI provider constraint from >= 6.0 to >= 8.0 (< 9.0 for modules, ~> 8.0 for examples) to align with latest provider capabilities. Updated README documentation to reflect new version requirements.

## `v1.0.0` (2026-04-04)

- :twisted_rightwards_arrows:**[PR #33](https://github.com/langburd/terraform-oci-free-tier-modules/pull/33)** - feat(phase2): add databases and notifications modules
- feat(notifications): add notification topic and subscription module<br><br>Implements oci_ons_notification_topic and oci_ons_subscription (for_each) supporting<br>EMAIL, HTTPS, SLACK, PAGERDUTY, GFC protocols, and 4 test scenarios.<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(phase2): address review comments — add validations and rejection tests<br><br>- autonomous_database: mark connection_strings/urls as sensitive<br>- autonomous_database: add compute_model validation (ECPU|OCPU)<br>- autonomous_database: fix data_storage_size_in_gb lower bound (>=1)<br>- autonomous_database: add rejects_invalid_compute_model test<br>- mysql: enforce is_highly_available == false via validation<br>- mysql: add rejects_highly_available test<br>- notifications: add topic_name validation (alphanumeric/hyphen/underscore, 1-256)<br>- notifications: add rejects_invalid_topic_name test<br>- nosql: add rejects_write_units_above_50 test<br><br>Co-Authored-By: Claude Sonnet <noreply@anthropic.com>