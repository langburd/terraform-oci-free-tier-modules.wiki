# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_certificates" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/certificates/v2.1.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.5 |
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
| [oci_certificates_management_certificate.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/certificates_management_certificate) | resource |
| [oci_certificates_management_certificate_authority.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/certificates_management_certificate_authority) | resource |
| [oci_identity_policy.kms](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/identity_policy) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_ca_common_name"></a> [ca\_common\_name](#input\_ca\_common\_name) | (Required) Common name (CN) for the certificate authority subject. | `string` | n/a | yes |
| <a name="input_ca_config_type"></a> [ca\_config\_type](#input\_ca\_config\_type) | (Optional) Configuration type for the certificate authority. | `string` | `"ROOT_CA_GENERATED_INTERNALLY"` | no |
| <a name="input_ca_name"></a> [ca\_name](#input\_ca\_name) | (Required) Name of the certificate authority. | `string` | n/a | yes |
| <a name="input_ca_signing_algorithm"></a> [ca\_signing\_algorithm](#input\_ca\_signing\_algorithm) | (Optional) Signing algorithm for the certificate authority. | `string` | `"SHA256_WITH_RSA"` | no |
| <a name="input_ca_validity_time_of_validity_not_after"></a> [ca\_validity\_time\_of\_validity\_not\_after](#input\_ca\_validity\_time\_of\_validity\_not\_after) | (Optional) RFC3339 timestamp after which the CA certificate is no longer valid. Defaults to 3 years from plan time. Must include non-zero fractional seconds (e.g. .001Z); the API rejects timestamps without them. Rotate CA certificates before expiry -- use OCI Certificate Authority rotation features for seamless renewal. | `string` | `null` | no |
| <a name="input_certificate_common_name"></a> [certificate\_common\_name](#input\_certificate\_common\_name) | (Optional) Common name (CN) for the certificate subject. Required when create\_certificate is true. | `string` | `null` | no |
| <a name="input_certificate_config_type"></a> [certificate\_config\_type](#input\_certificate\_config\_type) | (Optional) Configuration type for the certificate. | `string` | `"ISSUED_BY_INTERNAL_CA"` | no |
| <a name="input_certificate_key_algorithm"></a> [certificate\_key\_algorithm](#input\_certificate\_key\_algorithm) | (Optional) Key algorithm for the certificate. | `string` | `"RSA4096"` | no |
| <a name="input_certificate_name"></a> [certificate\_name](#input\_certificate\_name) | (Optional) Name of the certificate. | `string` | `"certificate"` | no |
| <a name="input_certificate_profile_type"></a> [certificate\_profile\_type](#input\_certificate\_profile\_type) | (Optional) Profile type for the certificate. | `string` | `"TLS_SERVER_OR_CLIENT"` | no |
| <a name="input_certificate_renewal_rule"></a> [certificate\_renewal\_rule](#input\_certificate\_renewal\_rule) | (Optional) Automatic renewal rule for the certificate: renewal\_interval and advance\_renewal\_period as ISO-8601 durations (e.g. P365D and P30D). Null disables automatic renewal. | <pre>object({<br/>    renewal_interval       = string<br/>    advance_renewal_period = string<br/>  })</pre> | `null` | no |
| <a name="input_certificate_subject_alternative_names"></a> [certificate\_subject\_alternative\_names](#input\_certificate\_subject\_alternative\_names) | (Optional) Subject alternative names for the certificate, as a list of { type, value } objects. type is DNS or IP. | <pre>list(object({<br/>    type  = string<br/>    value = string<br/>  }))</pre> | `[]` | no |
| <a name="input_certificate_validity_time_of_validity_not_after"></a> [certificate\_validity\_time\_of\_validity\_not\_after](#input\_certificate\_validity\_time\_of\_validity\_not\_after) | (Optional) RFC3339 timestamp after which the certificate is no longer valid. Defaults to 1 year from plan time. Must include non-zero fractional seconds (e.g. .001Z); the API rejects timestamps without them. Certificates should be rotated annually or sooner -- automate renewal to avoid service outages. | `string` | `null` | no |
| <a name="input_certificates_defined_tags"></a> [certificates\_defined\_tags](#input\_certificates\_defined\_tags) | (Optional) Defined tags for the certificate authority and certificate. | `map(string)` | `{}` | no |
| <a name="input_certificates_freeform_tags"></a> [certificates\_freeform\_tags](#input\_certificates\_freeform\_tags) | (Optional) Free-form tags for the certificate authority and certificate. | `map(string)` | `{}` | no |
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | (Required) OCID of the compartment in which to create the certificate authority. | `string` | n/a | yes |
| <a name="input_create_certificate"></a> [create\_certificate](#input\_create\_certificate) | (Optional) Whether to create a certificate issued by the certificate authority. | `bool` | `false` | no |
| <a name="input_create_kms_policy"></a> [create\_kms\_policy](#input\_create\_kms\_policy) | (Optional) Whether to create the IAM policy that lets the certificate authority use kms\_key\_id. Static boolean; the policy is created before the CA. | `bool` | `false` | no |
| <a name="input_kms_compartment_id"></a> [kms\_compartment\_id](#input\_kms\_compartment\_id) | (Optional) OCID of the compartment holding the KMS key, when it differs from compartment\_id. With create\_kms\_policy, the policy is created there. Defaults to compartment\_id. | `string` | `null` | no |
| <a name="input_kms_key_id"></a> [kms\_key\_id](#input\_kms\_key\_id) | (Required) OCID of the KMS key used to protect the certificate authority's private key. | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_certificate_authority_id"></a> [certificate\_authority\_id](#output\_certificate\_authority\_id) | OCID of the certificate authority. |
| <a name="output_certificate_id"></a> [certificate\_id](#output\_certificate\_id) | OCID of the certificate. Returns null when create\_certificate is false. |

<!-- END_TF_DOCS -->

# Changelog

## `v2.1.0` (2026-10-18)

- :twisted_rightwards_arrows:**[PR #59](https://github.com/langburd/terraform-oci-free-tier-modules/pull/59)** - feat: BYOC certificates for MySQL HeatWave
- feat(certificates): add SANs, renewal rule and CA KMS policy<br><br>Add certificate_subject_alternative_names, certificate_renewal_rule and an optional IAM policy (create_kms_policy, kms_compartment_id) that lets the CA use its KMS key; the CA depends on it.
- fix(certificates): accept KMS key OCIDs with a vault segment
- fix(certificates): send validity timestamps the Certificates API accepts
- fix: address code review findings<br><br>- oci/certificates/variables.tf: validate certificate_renewal_rule ISO-8601 durations<br>- oci/certificates/variables.tf: validate SAN values per type (IP/DNS)<br>- oci/certificates/tests: rejection runs for renewal rule and SAN values, vault-style key OCID acceptance<br>- oci/mysql/main.tf: emit secure_connections only for BYOC so defaults match prior behaviour<br>- oci/mysql/variables.tf: certificate_id must be null when certificate_generation_type is SYSTEM<br>- oci/mysql/tests: assert no secure_connections for SYSTEM, add rejection run

<!-- techpivot/terraform-module-releaser:release-pr:1:langburd/terraform-oci-free-tier-modules#59 -->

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
- fix(certificates): compute validity dynamically and add required kms_key_id<br><br>Replace hardcoded CA/cert expiry dates with plantimestamp()-based locals<br>(CA: +3 years, cert: +1 year). Add required kms_key_id variable (was<br>silently missing from the resource). Update tests accordingly; all 7 pass.<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- Bump Terraform requirement to >= 1.0 and OCI provider to >= 8.0<br><br>Relaxed minimum Terraform version from 1.6.4 to 1.0 across all modules and examples to improve compatibility. Updated OCI provider constraint from >= 6.0 to >= 8.0 (< 9.0 for modules, ~> 8.0 for examples) to align with latest provider capabilities. Updated README documentation to reflect new version requirements.
- fix: address PR review comments from security remediation review<br><br>- README.md: update OCI provider minimum version to >= 8.0<br>- oci/certificates/providers.tf: bump required_version to >= 1.5<br>  (plantimestamp() was introduced in Terraform 1.5)<br>- oci/object_storage/providers.tf: bump required_version to >= 1.9<br>  (cross-variable validation blocks require Terraform 1.9)<br>- oci/bastion/variables.tf: remove default = [] from<br>  client_cidr_block_allow_list so the variable is genuinely required<br>  rather than having a default that always fails validation<br>- module READMEs: regenerated by terraform-docs<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

## `v1.0.0` (2026-04-04)

- :twisted_rightwards_arrows:**[PR #34](https://github.com/langburd/terraform-oci-free-tier-modules/pull/34)** - feat(phase3): add networking, security, and bastion modules
- feat(certificates): add certificate authority and certificate module<br><br>Adds oci/certificates module creating an OCI Certificate Authority with<br>optional issued certificate. Fixes certificate block name from<br>config_details to certificate_config per provider schema. Includes<br>plan-mode tests for CA-only default, certificate creation, and OCID<br>rejection.<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix(phase3): address review comments — add validations and tests<br><br>- vault: add vault_type validation (DEFAULT|VIRTUAL_PRIVATE) + rejection test<br>- certificates: add ca_config_type and certificate_config_type validations<br>- certificates: add cross-variable guard for certificate_common_name<br>- certificates: add 3 rejection test cases<br>- load_balancer: add listener_protocol validation (HTTP|HTTPS|TCP|UDP)<br>- load_balancer: add bandwidth assertions in defaults test<br>- network_load_balancer: add listener_protocol validation (TCP|UDP|TCP_AND_UDP|ANY)<br>- network_load_balancer: add rejects_invalid_policy test<br><br>Co-Authored-By: Claude Sonnet <noreply@anthropic.com>