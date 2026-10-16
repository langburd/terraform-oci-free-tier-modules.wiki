# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_identity" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/identity/v2.0.0"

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
| [oci_identity_compartment.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/identity_compartment) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_compartment_defined_tags"></a> [compartment\_defined\_tags](#input\_compartment\_defined\_tags) | (Optional) (Updatable) Defined tags for this resource. Each key is predefined and scoped to a namespace. | `map(string)` | `{}` | no |
| <a name="input_compartment_description"></a> [compartment\_description](#input\_compartment\_description) | (Required) (Updatable) The description you assign to the compartment during creation. Does not have to be unique, and it's changeable. | `string` | `"This is a compartment."` | no |
| <a name="input_compartment_enable_delete"></a> [compartment\_enable\_delete](#input\_compartment\_enable\_delete) | (Optional) Defaults to true. If set to false the provider will implicitly import the compartment if there is a name collision, and will not actually delete the compartment on destroy or removal of the resource declaration. If set to true, the provider will throw an error on a name collision with another compartment, and will attempt to delete the compartment on destroy or removal of the resource declaration. | `bool` | `true` | no |
| <a name="input_compartment_freeform_tags"></a> [compartment\_freeform\_tags](#input\_compartment\_freeform\_tags) | (Optional) (Updatable) Free-form tags for this resource. Each tag is a simple key-value pair with no predefined name, type, or namespace. | `map(string)` | `{}` | no |
| <a name="input_compartment_name"></a> [compartment\_name](#input\_compartment\_name) | (Optional) (Updatable) The name you assign to the compartment during creation. The name must be unique across all compartments in the parent compartment. Avoid entering confidential information. | `string` | `"My Compartment"` | no |
| <a name="input_oci_root_compartment"></a> [oci\_root\_compartment](#input\_oci\_root\_compartment) | The tenancy OCID a.k.a. root compartment, see README for CLI command to retrieve it. | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_compartment_defined_tags"></a> [compartment\_defined\_tags](#output\_compartment\_defined\_tags) | The defined tags of the compartment |
| <a name="output_compartment_description"></a> [compartment\_description](#output\_compartment\_description) | The description of the compartment |
| <a name="output_compartment_freeform_tags"></a> [compartment\_freeform\_tags](#output\_compartment\_freeform\_tags) | The freeform tags of the compartment |
| <a name="output_compartment_id"></a> [compartment\_id](#output\_compartment\_id) | The OCID of the compartment |
| <a name="output_compartment_name"></a> [compartment\_name](#output\_compartment\_name) | The name of the compartment |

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

## `v1.0.2` (2026-04-02)

- :twisted_rightwards_arrows:**[PR #28](https://github.com/langburd/terraform-oci-free-tier-modules/pull/28)** - fix: comprehensive codebase review fixes
- fix: comprehensive codebase review fixes<br><br>- Add OCID validation to identity module's oci_root_compartment variable<br>- Add compartment_name length validation to identity module<br>- Add profile_name non-empty validation to oci_profile_reader module<br>- Add precondition for missing profile with helpful error message<br>- Filter sensitive fields (key_file, fingerprint, passphrase) from oci_profile_reader output<br>- Make budget alert rule conditional via create_alert_rule variable<br>- Fix budget README usage example to match actual variable names<br>- Remove root_compartment_id output that just echoed input variable<br>- Standardize Terraform version constraint to >= 1.6.4 across all modules and examples<br>- Standardize OCI provider version constraint to >= 6.0 across all modules<br>- Align example provider versions to ~> 6.0<br>- Fix tflint install in CI (use unzip instead of gunzip hack)<br>- Pin Python to stable 3.13 instead of pre-release 3.14<br>- Remove commented-out code from CI workflow and pre-commit config<br>- Add comment explaining disabled terraform_module_pinned_source rule<br>- Add native Terraform tests for budget, identity, and oci_profile_reader modules<br><br>Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>
- fix: address comprehensive review findings<br><br>- examples: fix broken root_compartment_id output references<br>- oci_profile_reader: add whitespace validation + 2 more tests<br>- all modules: standardize variable block ordering (description→type→default)<br>- examples/two-profiles: add missing output descriptions<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix: address all PR review findings<br><br>- oci_profile_reader/main.tf: robust INI parser (trimspace for \r\n,<br>  spaces around =, whitespace-only line filter, can() guard)<br>- oci_profile_reader/outputs.tf: lookup() prevents index panic before<br>  precondition fires; description lists all 3 excluded sensitive fields<br>- oci_profile_reader/tests: document CI dependency for accepts_default test<br>- budget/variables.tf: fix budget_targets (Optional→Required), add<br>  integer validation to budget_amount, add 1-28 range to offset desc,<br>  note alert validations run regardless of create_alert_rule<br>- budget/outputs.tf: document null return when create_alert_rule=false<br>- budget/tests: +11 tests covering all untested validation blocks<br>- identity/variables.tf: fix compartment_name (Required→Optional)<br>- identity/tests: add compartment_enable_delete=false branch test<br>- pre-commit.yml: pin tool versions, set -euo pipefail, curl --fail<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

## `v1.0.1` (2026-04-02)

- :twisted_rightwards_arrows:**[PR #19](https://github.com/langburd/terraform-oci-free-tier-modules/pull/19)** - Add two-tenancies example and simplify identity module
- chore(identity): simplify identity module and add two-tenancies example<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

## `v1.0.0` (2026-04-02)

- :twisted_rightwards_arrows:**[PR #22](https://github.com/langburd/terraform-oci-free-tier-modules/pull/22)** - feat: add terraform-module-releaser workflow
- refactor: rename modules/ directory to oci/<br><br>Renames the top-level modules directory from `modules/` to `oci/` to<br>better reflect the provider scope. Updates all example source paths<br>and documentation accordingly.<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>