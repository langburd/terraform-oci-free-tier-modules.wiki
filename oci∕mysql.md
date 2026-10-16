# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_mysql" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/mysql/v2.0.0"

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
| [oci_mysql_mysql_db_system.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/mysql_mysql_db_system) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_admin_password"></a> [admin\_password](#input\_admin\_password) | (Required) The password for the administrative user. The password must be between 8 and 32 characters long, and must contain at least 1 numeric character, 1 lowercase character, 1 uppercase character, and 1 special character. | `string` | n/a | yes |
| <a name="input_admin_username"></a> [admin\_username](#input\_admin\_username) | (Optional) The username for the administrative user. | `string` | `"admin"` | no |
| <a name="input_availability_domain"></a> [availability\_domain](#input\_availability\_domain) | (Required) The availability domain on which to deploy the Read/Write endpoint. This should be the name of the availability domain (e.g. 'Uocm:PHX-AD-1'). Always Free MySQL is only available in the home region. | `string` | n/a | yes |
| <a name="input_backup_is_enabled"></a> [backup\_is\_enabled](#input\_backup\_is\_enabled) | (Optional) Whether to enable automatic backups for the MySQL DB System. | `bool` | `true` | no |
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | (Required) The OCID of the compartment where the MySQL DB System will be created. | `string` | n/a | yes |
| <a name="input_data_storage_size_in_gb"></a> [data\_storage\_size\_in\_gb](#input\_data\_storage\_size\_in\_gb) | (Optional) Initial size of the data volume in gigabytes that will be created and attached. Must be <= 50 for Always Free tier. | `number` | `50` | no |
| <a name="input_is_highly_available"></a> [is\_highly\_available](#input\_is\_highly\_available) | (Optional) Specifies if the DB System is highly available. Must be false for Always Free tier. | `bool` | `false` | no |
| <a name="input_mysql_defined_tags"></a> [mysql\_defined\_tags](#input\_mysql\_defined\_tags) | (Optional) (Updatable) Defined tags for the MySQL DB System resource. | `map(string)` | `{}` | no |
| <a name="input_mysql_display_name"></a> [mysql\_display\_name](#input\_mysql\_display\_name) | (Optional) (Updatable) The user-friendly name for the MySQL DB System. | `string` | `"mysql"` | no |
| <a name="input_mysql_freeform_tags"></a> [mysql\_freeform\_tags](#input\_mysql\_freeform\_tags) | (Optional) (Updatable) Free-form tags for the MySQL DB System resource. | `map(string)` | `{}` | no |
| <a name="input_shape_name"></a> [shape\_name](#input\_shape\_name) | (Optional) The name of the shape. The shape determines the resources allocated to the MySQL DB System. For Always Free, use 'MySQL.Free'. Shape availability varies by region. | `string` | `"MySQL.Free"` | no |
| <a name="input_subnet_id"></a> [subnet\_id](#input\_subnet\_id) | (Required) The OCID of the subnet the MySQL DB System is associated with. | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_mysql_db_system_id"></a> [mysql\_db\_system\_id](#output\_mysql\_db\_system\_id) | OCID of the MySQL DB System resource. |
| <a name="output_mysql_ip_address"></a> [mysql\_ip\_address](#output\_mysql\_ip\_address) | The IP address of the primary endpoint of the MySQL DB System. |
| <a name="output_mysql_port"></a> [mysql\_port](#output\_mysql\_port) | The port for primary endpoint of the MySQL DB System to listen on. |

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
- fix(mysql): add admin_password validation, document TLS/encryption, mark IP/port outputs sensitive<br><br>- H-4: add validation block enforcing 8-32 chars with upper/lower/digit/special requirements<br>- C-6: document OCI MySQL HeatWave service-level TLS enforcement in main.tf<br>- M-5: document Oracle-managed encryption-at-rest behavior in main.tf<br>- M-10: mark mysql_ip_address and mysql_port outputs sensitive = true<br>- Add rejects_weak_admin_password test run; all 7 tests pass<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- Bump Terraform requirement to >= 1.0 and OCI provider to >= 8.0<br><br>Relaxed minimum Terraform version from 1.6.4 to 1.0 across all modules and examples to improve compatibility. Updated OCI provider constraint from >= 6.0 to >= 8.0 (< 9.0 for modules, ~> 8.0 for examples) to align with latest provider capabilities. Updated README documentation to reflect new version requirements.

## `v1.0.0` (2026-04-04)

- :twisted_rightwards_arrows:**[PR #33](https://github.com/langburd/terraform-oci-free-tier-modules/pull/33)** - feat(phase2): add databases and notifications modules
- feat(mysql): add MySQL HeatWave standalone module<br><br>Implements oci_mysql_mysql_db_system with MySQL.Free shape default, backup policy,<br>deletion protection, and 5 test scenarios covering defaults, backup toggle, and validation.<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(phase2): address review comments — add validations and rejection tests<br><br>- autonomous_database: mark connection_strings/urls as sensitive<br>- autonomous_database: add compute_model validation (ECPU|OCPU)<br>- autonomous_database: fix data_storage_size_in_gb lower bound (>=1)<br>- autonomous_database: add rejects_invalid_compute_model test<br>- mysql: enforce is_highly_available == false via validation<br>- mysql: add rejects_highly_available test<br>- notifications: add topic_name validation (alphanumeric/hyphen/underscore, 1-256)<br>- notifications: add rejects_invalid_topic_name test<br>- nosql: add rejects_write_units_above_50 test<br><br>Co-Authored-By: Claude Sonnet <noreply@anthropic.com>