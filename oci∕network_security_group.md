# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_network_security_group" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/network_security_group/v2.0.0"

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
| [oci_core_network_security_group.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/core_network_security_group) | resource |
| [oci_core_network_security_group_security_rule.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/core_network_security_group_security_rule) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | Compartment OCID where the NSG will be created. | `string` | n/a | yes |
| <a name="input_egress_rules"></a> [egress\_rules](#input\_egress\_rules) | Map of egress (outbound) security rules. Use `destination` and `destination_type` to specify the traffic target. | <pre>map(object({<br/>    protocol         = string<br/>    destination      = optional(string)<br/>    destination_type = optional(string, "CIDR_BLOCK")<br/>    tcp_options = optional(object({<br/>      destination_port_range = object({<br/>        min = number<br/>        max = number<br/>      })<br/>    }))<br/>    udp_options = optional(object({<br/>      destination_port_range = object({<br/>        min = number<br/>        max = number<br/>      })<br/>    }))<br/>    icmp_options = optional(object({<br/>      type = number<br/>      code = optional(number) # null = all codes<br/>    }))<br/>    description = optional(string, "")<br/>  }))</pre> | `{}` | no |
| <a name="input_ingress_rules"></a> [ingress\_rules](#input\_ingress\_rules) | Map of ingress (inbound) security rules. Use `source` and `source_type` to specify the traffic origin. | <pre>map(object({<br/>    protocol    = string<br/>    source      = optional(string)<br/>    source_type = optional(string, "CIDR_BLOCK")<br/>    tcp_options = optional(object({<br/>      destination_port_range = object({<br/>        min = number<br/>        max = number<br/>      })<br/>    }))<br/>    udp_options = optional(object({<br/>      destination_port_range = object({<br/>        min = number<br/>        max = number<br/>      })<br/>    }))<br/>    icmp_options = optional(object({<br/>      type = number<br/>      code = optional(number) # null = all codes<br/>    }))<br/>    description = optional(string, "")<br/>  }))</pre> | `{}` | no |
| <a name="input_nsg_defined_tags"></a> [nsg\_defined\_tags](#input\_nsg\_defined\_tags) | Defined tags for the Network Security Group. | `map(string)` | `{}` | no |
| <a name="input_nsg_display_name"></a> [nsg\_display\_name](#input\_nsg\_display\_name) | Display name for the Network Security Group. | `string` | `"nsg"` | no |
| <a name="input_nsg_freeform_tags"></a> [nsg\_freeform\_tags](#input\_nsg\_freeform\_tags) | Free-form tags for the Network Security Group. | `map(string)` | `{}` | no |
| <a name="input_vcn_id"></a> [vcn\_id](#input\_vcn\_id) | VCN OCID in which the NSG will be created. | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_nsg_id"></a> [nsg\_id](#output\_nsg\_id) | OCID of the Network Security Group. |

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

- :twisted_rightwards_arrows:**[PR #41](https://github.com/langburd/terraform-oci-free-tier-modules/pull/41)** - feat: Kubernetes on OCI Free Tier (NSG, security_list, OKE cluster/node_pool, K3s)
- feat: add oci/network_security_group module<br><br>Adds a new reusable module for creating OCI Network Security Groups with<br>configurable ingress and egress rules, including TCP, UDP, and ICMP options.<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix: address code review findings in network_security_group module<br><br>- Prefix for_each keys with direction (ingress_/egress_) to prevent<br>  silent key collisions when merge() is used<br>- Change icmp_options.code default from -1 to null (null = all codes<br>  in the OCI API; -1 is not a valid value)<br>- Improve ingress_rules and egress_rules variable descriptions to<br>  clarify source/destination field semantics per direction<br>- Update tests: assert direction and source/destination on specific<br>  rules using prefixed keys; add mixed ingress+egress test<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix: address PR review comments<br><br>- oci/k3s_cluster: expose ssh_extra_args variable, fix replayable=false, split server/agent playbooks<br>- oci/k3s_cluster: use path.module without abspath<br>- oci/k3s_cluster: change ssh_user default to opc (Oracle Linux default user)<br>- oci/oke_cluster: default is_pod_security_policy_enabled to false (PSP removed in K8s 1.25)<br>- oci/oke_node_pool: remove E2.1.Micro from OKE shape validation; document AD placement<br>- oci/network_security_group: remove unused destination from ingress_rules type, source from egress_rules<br>- examples/free-tier-k3s-cluster: add allowed_mgmt_cidrs variable, fix ssh_user to opc, warn on TLS key in state<br>- examples/free-tier-kubernetes-oke: use oci_core_services data source instead of hard-coded IAD label<br><br>Co-Authored-By: Claude Sonnet <noreply@anthropic.com>