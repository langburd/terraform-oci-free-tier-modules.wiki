# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_autonomous_database" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/autonomous_database/v2.0.0"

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
| [oci_database_autonomous_database.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/database_autonomous_database) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_admin_password"></a> [admin\_password](#input\_admin\_password) | (Required) The password for the ADMIN user. Must be 12 to 30 characters and contain at least one uppercase, one lowercase, one numeric, and one special character. | `string` | n/a | yes |
| <a name="input_autonomous_database_defined_tags"></a> [autonomous\_database\_defined\_tags](#input\_autonomous\_database\_defined\_tags) | (Optional) (Updatable) Defined tags for the Autonomous Database resource. | `map(string)` | `{}` | no |
| <a name="input_autonomous_database_freeform_tags"></a> [autonomous\_database\_freeform\_tags](#input\_autonomous\_database\_freeform\_tags) | (Optional) (Updatable) Free-form tags for the Autonomous Database resource. | `map(string)` | `{}` | no |
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | (Required) The OCID of the compartment where the Autonomous Database will be created. | `string` | n/a | yes |
| <a name="input_compute_count"></a> [compute\_count](#input\_compute\_count) | (Optional) The number of compute units (ECPUs or OCPUs) for the Autonomous Database. Minimum is 2 per provider API requirements. | `number` | `2` | no |
| <a name="input_compute_model"></a> [compute\_model](#input\_compute\_model) | (Optional) The compute model of the Autonomous Database (ECPU or OCPU). For Always Free, only ECPU is supported. | `string` | `"ECPU"` | no |
| <a name="input_data_storage_size_in_gb"></a> [data\_storage\_size\_in\_gb](#input\_data\_storage\_size\_in\_gb) | (Optional) The size, in gigabytes, of the data volume that will be created and attached to the database. Always Free databases are fixed at 20 GB. | `number` | `20` | no |
| <a name="input_db_name"></a> [db\_name](#input\_db\_name) | (Required) The database name. Must start with a letter, be alphanumeric only, and be at most 14 characters. | `string` | n/a | yes |
| <a name="input_db_version"></a> [db\_version](#input\_db\_version) | (Optional) A valid Oracle Database version for Autonomous Database. If not specified, the latest version is used. | `string` | `null` | no |
| <a name="input_db_workload"></a> [db\_workload](#input\_db\_workload) | (Optional) (Updatable) The Autonomous Database workload type. Valid values: OLTP, DW, AJD, APEX. | `string` | `"OLTP"` | no |
| <a name="input_display_name"></a> [display\_name](#input\_display\_name) | (Optional) (Updatable) The user-friendly name for the Autonomous Database. | `string` | `"autonomous-database"` | no |
| <a name="input_is_free_tier"></a> [is\_free\_tier](#input\_is\_free\_tier) | (Optional) Indicates if the database is an Always Free resource. Always Free databases have no additional charges. | `bool` | `true` | no |
| <a name="input_is_mtls_connection_required"></a> [is\_mtls\_connection\_required](#input\_is\_mtls\_connection\_required) | (Optional) (Updatable) Indicates whether the Autonomous Database requires mTLS connections. Defaults to true (secure). Set to false only if your client library cannot use mTLS. | `bool` | `true` | no |
| <a name="input_whitelisted_ips"></a> [whitelisted\_ips](#input\_whitelisted\_ips) | (Optional) (Updatable) Client IP access control list (ACL). For private deployments, configure IP ACLs to restrict database access to known CIDR ranges or OCID-based sources. When empty, no IP restriction is applied. | `list(string)` | `[]` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_autonomous_database_id"></a> [autonomous\_database\_id](#output\_autonomous\_database\_id) | OCID of the Autonomous Database resource. |
| <a name="output_connection_strings"></a> [connection\_strings](#output\_connection\_strings) | The connection string used to connect to the Autonomous Database. |
| <a name="output_connection_urls"></a> [connection\_urls](#output\_connection\_urls) | The URLs for accessing Oracle Application Express (APEX) and SQL Developer Web with a browser from a Compute instance. |
| <a name="output_db_name"></a> [db\_name](#output\_db\_name) | The database name. |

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
- fix(autonomous_database): enforce mTLS by default, add admin_password validation, improve whitelisted_ips description<br><br>- C-5: Change is_mtls_connection_required default from false to true (breaking)<br>- H-3: Add validation block on admin_password (12-30 chars, upper/lower/digit/special)<br>- M-1: Improve whitelisted_ips description for security context<br>- Update test: assert is_mtls_connection_required defaults to true<br>- Add rejects_weak_admin_password rejection run<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- Bump Terraform requirement to >= 1.0 and OCI provider to >= 8.0<br><br>Relaxed minimum Terraform version from 1.6.4 to 1.0 across all modules and examples to improve compatibility. Updated OCI provider constraint from >= 6.0 to >= 8.0 (< 9.0 for modules, ~> 8.0 for examples) to align with latest provider capabilities. Updated README documentation to reflect new version requirements.

## `v1.0.0` (2026-04-04)

- :twisted_rightwards_arrows:**[PR #33](https://github.com/langburd/terraform-oci-free-tier-modules/pull/33)** - feat(phase2): add databases and notifications modules
- feat(autonomous_database): add Always Free autonomous database module<br><br>Implements oci_database_autonomous_database with OLTP/DW/AJD/APEX workload support,<br>free tier constraints, and 8 test scenarios covering defaults, validation rejection cases.<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(phase2): address review comments — add validations and rejection tests<br><br>- autonomous_database: mark connection_strings/urls as sensitive<br>- autonomous_database: add compute_model validation (ECPU|OCPU)<br>- autonomous_database: fix data_storage_size_in_gb lower bound (>=1)<br>- autonomous_database: add rejects_invalid_compute_model test<br>- mysql: enforce is_highly_available == false via validation<br>- mysql: add rejects_highly_available test<br>- notifications: add topic_name validation (alphanumeric/hyphen/underscore, 1-256)<br>- notifications: add rejects_invalid_topic_name test<br>- nosql: add rejects_write_units_above_50 test<br><br>Co-Authored-By: Claude Sonnet <noreply@anthropic.com>