# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_monitoring" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/monitoring/v2.0.0"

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
| [oci_monitoring_alarm.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/monitoring_alarm) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_alarm_body"></a> [alarm\_body](#input\_alarm\_body) | (Optional) (Updatable) The human-readable content of the delivered alarm notification. | `string` | `null` | no |
| <a name="input_alarm_defined_tags"></a> [alarm\_defined\_tags](#input\_alarm\_defined\_tags) | Defined tags for the alarm resource. | `map(string)` | `{}` | no |
| <a name="input_alarm_display_name"></a> [alarm\_display\_name](#input\_alarm\_display\_name) | (Required) A user-friendly name for the alarm. | `string` | n/a | yes |
| <a name="input_alarm_freeform_tags"></a> [alarm\_freeform\_tags](#input\_alarm\_freeform\_tags) | Free-form tags for the alarm resource. | `map(string)` | `{}` | no |
| <a name="input_alarm_is_enabled"></a> [alarm\_is\_enabled](#input\_alarm\_is\_enabled) | (Optional) (Updatable) Whether the alarm is enabled. Defaults to true. | `bool` | `true` | no |
| <a name="input_alarm_namespace"></a> [alarm\_namespace](#input\_alarm\_namespace) | (Required) The source service or application emitting the metric that is evaluated by the alarm. For example: oci\_computeagent. | `string` | n/a | yes |
| <a name="input_alarm_query"></a> [alarm\_query](#input\_alarm\_query) | (Required) The Monitoring Query Language (MQL) expression that defines the metric being evaluated by the alarm. For example: CpuUtilization[1m].mean() > 80. | `string` | n/a | yes |
| <a name="input_alarm_severity"></a> [alarm\_severity](#input\_alarm\_severity) | (Optional) (Updatable) The perceived type of response required when the alarm is in the firing state. Valid values: CRITICAL, ERROR, WARNING, INFO. | `string` | `"WARNING"` | no |
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | (Required) The OCID of the compartment containing the alarm. | `string` | n/a | yes |
| <a name="input_destinations"></a> [destinations](#input\_destinations) | (Required) A list of destinations to which the notifications for this alarm are sent. Each destination is a topic OCID. | `list(string)` | n/a | yes |
| <a name="input_metric_compartment_id"></a> [metric\_compartment\_id](#input\_metric\_compartment\_id) | (Required) The OCID of the compartment containing the metric being evaluated by the alarm. | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_alarm_id"></a> [alarm\_id](#output\_alarm\_id) | OCID of the monitoring alarm. |
| <a name="output_alarm_state"></a> [alarm\_state](#output\_alarm\_state) | The current lifecycle state of the alarm. |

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
- Bump Terraform requirement to >= 1.0 and OCI provider to >= 8.0<br><br>Relaxed minimum Terraform version from 1.6.4 to 1.0 across all modules and examples to improve compatibility. Updated OCI provider constraint from >= 6.0 to >= 8.0 (< 9.0 for modules, ~> 8.0 for examples) to align with latest provider capabilities. Updated README documentation to reflect new version requirements.