# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_oci_profile_reader" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/oci_profile_reader/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.6.1 |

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
| <a name="output_oci_profile_data"></a> [oci\_profile\_data](#output\_oci\_profile\_data) | The data from the OCI profile |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-04-02)

- :twisted_rightwards_arrows:**[PR #22](https://github.com/langburd/terraform-oci-free-tier-modules/pull/22)** - feat: add terraform-module-releaser workflow
- refactor: rename modules/ directory to oci/<br><br>Renames the top-level modules directory from `modules/` to `oci/` to<br>better reflect the provider scope. Updates all example source paths<br>and documentation accordingly.<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>