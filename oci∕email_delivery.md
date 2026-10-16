# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_email_delivery" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/email_delivery/v2.0.0"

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
| [oci_email_dkim.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/email_dkim) | resource |
| [oci_email_email_domain.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/email_email_domain) | resource |
| [oci_email_sender.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/email_sender) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | (Required) The OCID of the compartment containing the email delivery resources. | `string` | n/a | yes |
| <a name="input_create_dkim"></a> [create\_dkim](#input\_create\_dkim) | (Optional) Whether to create a DKIM record for the email domain. Defaults to true. | `bool` | `true` | no |
| <a name="input_dkim_name"></a> [dkim\_name](#input\_dkim\_name) | (Optional) The name of the DKIM selector. Used as the DKIM selector prefix. | `string` | `"dkim"` | no |
| <a name="input_email_defined_tags"></a> [email\_defined\_tags](#input\_email\_defined\_tags) | Defined tags for the email delivery resources. | `map(string)` | `{}` | no |
| <a name="input_email_domain_name"></a> [email\_domain\_name](#input\_email\_domain\_name) | (Required) The name of the email domain (e.g. example.com). | `string` | n/a | yes |
| <a name="input_email_freeform_tags"></a> [email\_freeform\_tags](#input\_email\_freeform\_tags) | Free-form tags for the email delivery resources. | `map(string)` | `{}` | no |
| <a name="input_sender_email_address"></a> [sender\_email\_address](#input\_sender\_email\_address) | (Required) The email address of the sender. | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_dkim_cname_record_value"></a> [dkim\_cname\_record\_value](#output\_dkim\_cname\_record\_value) | The DNS CNAME record value for DKIM verification. Returns null when create\_dkim is false. |
| <a name="output_dkim_id"></a> [dkim\_id](#output\_dkim\_id) | OCID of the DKIM resource. Returns null when create\_dkim is false. |
| <a name="output_email_domain_id"></a> [email\_domain\_id](#output\_email\_domain\_id) | OCID of the email domain. |
| <a name="output_sender_id"></a> [sender\_id](#output\_sender\_id) | OCID of the email sender. |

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
- feat(email_delivery): add email domain, sender, and DKIM module<br><br>Adds oci/email_delivery module for OCI Email Delivery resources with<br>email address validation, optional DKIM creation, and 4 test scenarios.<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(phase4): address review comments — add validations and rejection tests<br><br>- monitoring: add OCID validation for destinations list + rejection test<br>- logging: add log_type enum validation (CUSTOM|SERVICE|AUDIT) + rejection test<br>- vpn: add CIDR validation for static_routes + rejection test<br>- vpn: add drg_attachment_display_name variable, fix attachment display_name<br>- connector_hub: add OCID validation for target_topic_id<br>- connector_hub: add rejects_invalid_target_kind test<br>- email_delivery: add dkim_name format validation (alphanumeric+hyphens, max 36)<br><br>Co-Authored-By: Claude Sonnet <noreply@anthropic.com>