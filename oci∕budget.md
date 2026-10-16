# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_budget" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/budget/v2.0.0"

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
| [oci_budget_alert_rule.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/budget_alert_rule) | resource |
| [oci_budget_budget.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/budget_budget) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_alert_defined_tags"></a> [alert\_defined\_tags](#input\_alert\_defined\_tags) | Defined tags for the alert rule. | `map(string)` | `{}` | no |
| <a name="input_alert_description"></a> [alert\_description](#input\_alert\_description) | Description for alert rule. | `string` | `""` | no |
| <a name="input_alert_display_name"></a> [alert\_display\_name](#input\_alert\_display\_name) | Display name of the alert rule. Only a-zA-Z0-9.-\_ characters are allowed. | `string` | `"Alert_on_0.01_forecast_spend"` | no |
| <a name="input_alert_freeform_tags"></a> [alert\_freeform\_tags](#input\_alert\_freeform\_tags) | Free-form tags for the alert rule. | `map(string)` | `{}` | no |
| <a name="input_alert_message"></a> [alert\_message](#input\_alert\_message) | Custom message for alert notification. | `string` | `""` | no |
| <a name="input_alert_recipients"></a> [alert\_recipients](#input\_alert\_recipients) | (Optional) Comma-separated list of email addresses to receive the alert. Each address must be a valid email format (e.g. 'admin@example.com, ops@example.com'). | `string` | `""` | no |
| <a name="input_alert_threshold"></a> [alert\_threshold](#input\_alert\_threshold) | Threshold value for triggering the alert. | `number` | `1` | no |
| <a name="input_alert_threshold_type"></a> [alert\_threshold\_type](#input\_alert\_threshold\_type) | Type of threshold. | `string` | `"PERCENTAGE"` | no |
| <a name="input_alert_type"></a> [alert\_type](#input\_alert\_type) | Type of alert rule. | `string` | `"FORECAST"` | no |
| <a name="input_budget_amount"></a> [budget\_amount](#input\_budget\_amount) | (Required) (Updatable) The amount of the budget expressed as a whole number in the currency of the customer's rate card. | `number` | `1` | no |
| <a name="input_budget_compartment_id"></a> [budget\_compartment\_id](#input\_budget\_compartment\_id) | Compartment OCID for the budget. Must be the root tenancy OCID. | `string` | n/a | yes |
| <a name="input_budget_defined_tags"></a> [budget\_defined\_tags](#input\_budget\_defined\_tags) | Defined tags for the budget. | `map(string)` | `{}` | no |
| <a name="input_budget_description"></a> [budget\_description](#input\_budget\_description) | Description of the budget. | `string` | `""` | no |
| <a name="input_budget_display_name"></a> [budget\_display\_name](#input\_budget\_display\_name) | Display name for the budget. Only a-zA-Z0-9.-\_ characters are allowed. | `string` | `"MonthlyBudget"` | no |
| <a name="input_budget_freeform_tags"></a> [budget\_freeform\_tags](#input\_budget\_freeform\_tags) | Free-form tags for the budget. | `map(string)` | `{}` | no |
| <a name="input_budget_processing_period_start_offset"></a> [budget\_processing\_period\_start\_offset](#input\_budget\_processing\_period\_start\_offset) | (Optional) (Updatable) The number of days offset from the first day of the month, at which the budget processing period starts. In months that have fewer days than this value, processing will begin on the last day of that month. For example, for a value of 12, processing starts every month on the 12th at midnight. Valid values: 1 to 28. | `number` | `1` | no |
| <a name="input_budget_processing_period_type"></a> [budget\_processing\_period\_type](#input\_budget\_processing\_period\_type) | Processing period type (INVOICE or MONTH). | `string` | `"MONTH"` | no |
| <a name="input_budget_reset_period"></a> [budget\_reset\_period](#input\_budget\_reset\_period) | (Required) (Updatable) The reset period for the budget. Valid value is MONTHLY. | `string` | `"MONTHLY"` | no |
| <a name="input_budget_target_type"></a> [budget\_target\_type](#input\_budget\_target\_type) | The type of target for the budget. | `string` | `"COMPARTMENT"` | no |
| <a name="input_budget_targets"></a> [budget\_targets](#input\_budget\_targets) | (Required) The list of targets on which the budget is applied. If targetType is 'COMPARTMENT', the targets contain the list of compartment OCIDs. If targetType is 'TAG', the targets contain the list of cost tracking tag identifiers in the form of '{tagNamespace}.{tagKey}.{tagValue}'. Currently, the array should contain exactly one item. | `list(string)` | n/a | yes |
| <a name="input_create_alert_rule"></a> [create\_alert\_rule](#input\_create\_alert\_rule) | Whether to create a budget alert rule. Note: alert variable validations (alert\_type, alert\_threshold, etc.) are always enforced by Terraform regardless of this setting. | `bool` | `true` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_alert_rule_id"></a> [alert\_rule\_id](#output\_alert\_rule\_id) | OCID of the budget alert rule. Returns null when create\_alert\_rule is false. |
| <a name="output_budget_id"></a> [budget\_id](#output\_budget\_id) | OCID of the budget resource. |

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

## `v1.0.2` (2026-04-02)

- :twisted_rightwards_arrows:**[PR #28](https://github.com/langburd/terraform-oci-free-tier-modules/pull/28)** - fix: comprehensive codebase review fixes
- fix: comprehensive codebase review fixes<br><br>- Add OCID validation to identity module's oci_root_compartment variable<br>- Add compartment_name length validation to identity module<br>- Add profile_name non-empty validation to oci_profile_reader module<br>- Add precondition for missing profile with helpful error message<br>- Filter sensitive fields (key_file, fingerprint, passphrase) from oci_profile_reader output<br>- Make budget alert rule conditional via create_alert_rule variable<br>- Fix budget README usage example to match actual variable names<br>- Remove root_compartment_id output that just echoed input variable<br>- Standardize Terraform version constraint to >= 1.6.4 across all modules and examples<br>- Standardize OCI provider version constraint to >= 6.0 across all modules<br>- Align example provider versions to ~> 6.0<br>- Fix tflint install in CI (use unzip instead of gunzip hack)<br>- Pin Python to stable 3.13 instead of pre-release 3.14<br>- Remove commented-out code from CI workflow and pre-commit config<br>- Add comment explaining disabled terraform_module_pinned_source rule<br>- Add native Terraform tests for budget, identity, and oci_profile_reader modules<br><br>Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>
- fix: address comprehensive review findings<br><br>- examples: fix broken root_compartment_id output references<br>- oci_profile_reader: add whitespace validation + 2 more tests<br>- all modules: standardize variable block ordering (description→type→default)<br>- examples/two-profiles: add missing output descriptions<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix: address all PR review findings<br><br>- oci_profile_reader/main.tf: robust INI parser (trimspace for \r\n,<br>  spaces around =, whitespace-only line filter, can() guard)<br>- oci_profile_reader/outputs.tf: lookup() prevents index panic before<br>  precondition fires; description lists all 3 excluded sensitive fields<br>- oci_profile_reader/tests: document CI dependency for accepts_default test<br>- budget/variables.tf: fix budget_targets (Optional→Required), add<br>  integer validation to budget_amount, add 1-28 range to offset desc,<br>  note alert validations run regardless of create_alert_rule<br>- budget/outputs.tf: document null return when create_alert_rule=false<br>- budget/tests: +11 tests covering all untested validation blocks<br>- identity/variables.tf: fix compartment_name (Required→Optional)<br>- identity/tests: add compartment_enable_delete=false branch test<br>- pre-commit.yml: pin tool versions, set -euo pipefail, curl --fail<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

## `v1.0.1` (2026-04-02)

- :twisted_rightwards_arrows:**[PR #24](https://github.com/langburd/terraform-oci-free-tier-modules/pull/24)** - fix(budget): add input validations and fix alert display_name default
- chore: update terraform-docs generated output<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

## `v1.0.0` (2026-04-02)

- :twisted_rightwards_arrows:**[PR #22](https://github.com/langburd/terraform-oci-free-tier-modules/pull/22)** - feat: add terraform-module-releaser workflow
- refactor: rename modules/ directory to oci/<br><br>Renames the top-level modules directory from `modules/` to `oci/` to<br>better reflect the provider scope. Updates all example source paths<br>and documentation accordingly.<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>