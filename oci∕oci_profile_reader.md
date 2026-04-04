# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_oci_profile_reader" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/oci_profile_reader/v1.0.2"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.0 |

## Providers

No providers.

## Modules

No modules.

## Resources

No resources.

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_profile_name"></a> [profile\_name](#input\_profile\_name) | The name of the OCI profile to read | `string` | `"DEFAULT"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_oci_profile_data"></a> [oci\_profile\_data](#output\_oci\_profile\_data) | The data from the OCI profile (sensitive fields fingerprint, key\_file, and passphrase are excluded) |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.2` (2026-04-04)

- :twisted_rightwards_arrows:**[PR #37](https://github.com/langburd/terraform-oci-free-tier-modules/pull/37)** - security: implement 30-finding remediation plan across 14 OCI modules
- Bump Terraform requirement to >= 1.0 and OCI provider to >= 8.0<br><br>Relaxed minimum Terraform version from 1.6.4 to 1.0 across all modules and examples to improve compatibility. Updated OCI provider constraint from >= 6.0 to >= 8.0 (< 9.0 for modules, ~> 8.0 for examples) to align with latest provider capabilities. Updated README documentation to reflect new version requirements.

## `v1.0.1` (2026-04-02)

- :twisted_rightwards_arrows:**[PR #28](https://github.com/langburd/terraform-oci-free-tier-modules/pull/28)** - fix: comprehensive codebase review fixes
- fix: comprehensive codebase review fixes<br><br>- Add OCID validation to identity module's oci_root_compartment variable<br>- Add compartment_name length validation to identity module<br>- Add profile_name non-empty validation to oci_profile_reader module<br>- Add precondition for missing profile with helpful error message<br>- Filter sensitive fields (key_file, fingerprint, passphrase) from oci_profile_reader output<br>- Make budget alert rule conditional via create_alert_rule variable<br>- Fix budget README usage example to match actual variable names<br>- Remove root_compartment_id output that just echoed input variable<br>- Standardize Terraform version constraint to >= 1.6.4 across all modules and examples<br>- Standardize OCI provider version constraint to >= 6.0 across all modules<br>- Align example provider versions to ~> 6.0<br>- Fix tflint install in CI (use unzip instead of gunzip hack)<br>- Pin Python to stable 3.13 instead of pre-release 3.14<br>- Remove commented-out code from CI workflow and pre-commit config<br>- Add comment explaining disabled terraform_module_pinned_source rule<br>- Add native Terraform tests for budget, identity, and oci_profile_reader modules<br><br>Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>
- fix: address comprehensive review findings<br><br>- examples: fix broken root_compartment_id output references<br>- oci_profile_reader: add whitespace validation + 2 more tests<br>- all modules: standardize variable block ordering (description→type→default)<br>- examples/two-profiles: add missing output descriptions<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix: address all PR review findings<br><br>- oci_profile_reader/main.tf: robust INI parser (trimspace for \r\n,<br>  spaces around =, whitespace-only line filter, can() guard)<br>- oci_profile_reader/outputs.tf: lookup() prevents index panic before<br>  precondition fires; description lists all 3 excluded sensitive fields<br>- oci_profile_reader/tests: document CI dependency for accepts_default test<br>- budget/variables.tf: fix budget_targets (Optional→Required), add<br>  integer validation to budget_amount, add 1-28 range to offset desc,<br>  note alert validations run regardless of create_alert_rule<br>- budget/outputs.tf: document null return when create_alert_rule=false<br>- budget/tests: +11 tests covering all untested validation blocks<br>- identity/variables.tf: fix compartment_name (Required→Optional)<br>- identity/tests: add compartment_enable_delete=false branch test<br>- pre-commit.yml: pin tool versions, set -euo pipefail, curl --fail<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

## `v1.0.0` (2026-04-02)

- :twisted_rightwards_arrows:**[PR #22](https://github.com/langburd/terraform-oci-free-tier-modules/pull/22)** - feat: add terraform-module-releaser workflow
- refactor: rename modules/ directory to oci/<br><br>Renames the top-level modules directory from `modules/` to `oci/` to<br>better reflect the provider scope. Updates all example source paths<br>and documentation accordingly.<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>