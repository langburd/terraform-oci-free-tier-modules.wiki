# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_nosql" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/nosql/v2.0.0"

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
| [oci_nosql_index.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/nosql_index) | resource |
| [oci_nosql_table.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/nosql_table) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | (Required) The OCID of the compartment where the NoSQL table will be created. | `string` | n/a | yes |
| <a name="input_ddl_statement"></a> [ddl\_statement](#input\_ddl\_statement) | (Required) Represents the table schema information as a DDL statement, e.g. 'CREATE TABLE foo (id INTEGER, name STRING, PRIMARY KEY(id))'. | `string` | n/a | yes |
| <a name="input_indexes"></a> [indexes](#input\_indexes) | (Optional) A map of indexes to create on the table. Each index must specify a list of key columns. | <pre>map(object({<br/>    keys = list(object({<br/>      column_name     = string<br/>      json_field_type = optional(string)<br/>    }))<br/>  }))</pre> | `{}` | no |
| <a name="input_nosql_defined_tags"></a> [nosql\_defined\_tags](#input\_nosql\_defined\_tags) | (Optional) (Updatable) Defined tags for the NoSQL table resource. | `map(string)` | `{}` | no |
| <a name="input_nosql_freeform_tags"></a> [nosql\_freeform\_tags](#input\_nosql\_freeform\_tags) | (Optional) (Updatable) Free-form tags for the NoSQL table resource. | `map(string)` | `{}` | no |
| <a name="input_table_limits_max_read_units"></a> [table\_limits\_max\_read\_units](#input\_table\_limits\_max\_read\_units) | (Optional) (Updatable) Maximum number of read units for the table. Valid range: 1-50. | `number` | `50` | no |
| <a name="input_table_limits_max_storage_in_gbs"></a> [table\_limits\_max\_storage\_in\_gbs](#input\_table\_limits\_max\_storage\_in\_gbs) | (Optional) (Updatable) Maximum storage capacity in gigabytes for the table. Valid range: 1-25. | `number` | `25` | no |
| <a name="input_table_limits_max_write_units"></a> [table\_limits\_max\_write\_units](#input\_table\_limits\_max\_write\_units) | (Optional) (Updatable) Maximum number of write units for the table. Valid range: 1-50. | `number` | `50` | no |
| <a name="input_table_name"></a> [table\_name](#input\_table\_name) | (Required) A user-friendly name for the table. Table name must contain only letters, numbers, and underscores. | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_table_id"></a> [table\_id](#output\_table\_id) | OCID of the NoSQL table resource. |
| <a name="output_table_name"></a> [table\_name](#output\_table\_name) | The name of the NoSQL table. |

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

- :twisted_rightwards_arrows:**[PR #33](https://github.com/langburd/terraform-oci-free-tier-modules/pull/33)** - feat(phase2): add databases and notifications modules
- feat(nosql): add NoSQL table module with index support<br><br>Implements oci_nosql_table and oci_nosql_index (for_each) with configurable table limits,<br>index support via dynamic keys, and 6 test scenarios covering defaults, indexes, and validation.<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>