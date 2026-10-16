# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_oke_node_pool" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/oke_node_pool/v2.0.0"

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
| [oci_containerengine_node_pool.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/containerengine_node_pool) | resource |
| [oci_identity_availability_domains.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/data-sources/identity_availability_domains) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_boot_volume_size_in_gbs"></a> [boot\_volume\_size\_in\_gbs](#input\_boot\_volume\_size\_in\_gbs) | Boot volume size in GBs for each node. | `number` | `50` | no |
| <a name="input_cluster_id"></a> [cluster\_id](#input\_cluster\_id) | OCID of the OKE cluster to which this node pool belongs. | `string` | n/a | yes |
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | OCID of the compartment in which to create the node pool. | `string` | n/a | yes |
| <a name="input_image_id"></a> [image\_id](#input\_image\_id) | OCID of the node image to use. | `string` | n/a | yes |
| <a name="input_is_pv_encryption_in_transit_enabled"></a> [is\_pv\_encryption\_in\_transit\_enabled](#input\_is\_pv\_encryption\_in\_transit\_enabled) | (Optional) Whether in-transit encryption is enabled for the boot volume. | `bool` | `true` | no |
| <a name="input_kubernetes_version"></a> [kubernetes\_version](#input\_kubernetes\_version) | Kubernetes version for the node pool (e.g. v1.32.1). | `string` | n/a | yes |
| <a name="input_node_count"></a> [node\_count](#input\_node\_count) | Total number of nodes to provision across all Availability Domains. Nodes are distributed round-robin across ADs; for even distribution use a multiple of the AD count in your region. | `number` | `2` | no |
| <a name="input_node_pool_defined_tags"></a> [node\_pool\_defined\_tags](#input\_node\_pool\_defined\_tags) | Defined tags to apply to the node pool. | `map(string)` | `{}` | no |
| <a name="input_node_pool_freeform_tags"></a> [node\_pool\_freeform\_tags](#input\_node\_pool\_freeform\_tags) | Freeform tags to apply to the node pool. | `map(string)` | `{}` | no |
| <a name="input_node_pool_name"></a> [node\_pool\_name](#input\_node\_pool\_name) | Display name for the node pool. | `string` | n/a | yes |
| <a name="input_node_shape"></a> [node\_shape](#input\_node\_shape) | Shape of each node. Only VM.Standard.A1.Flex is supported for OKE; VM.Standard.E2.1.Micro is not compatible with OKE node pools. | `string` | `"VM.Standard.A1.Flex"` | no |
| <a name="input_node_shape_memory_in_gbs"></a> [node\_shape\_memory\_in\_gbs](#input\_node\_shape\_memory\_in\_gbs) | Memory in GBs per node (only applies to Flex shapes). | `number` | `6` | no |
| <a name="input_node_shape_ocpus"></a> [node\_shape\_ocpus](#input\_node\_shape\_ocpus) | Number of OCPUs per node (only applies to Flex shapes). | `number` | `1` | no |
| <a name="input_nsg_ids"></a> [nsg\_ids](#input\_nsg\_ids) | List of NSG OCIDs to associate with node pool VNICs. | `list(string)` | `[]` | no |
| <a name="input_ssh_public_key"></a> [ssh\_public\_key](#input\_ssh\_public\_key) | SSH public key to inject into nodes. Must start with 'ssh-' or 'ecdsa-', or be null. | `string` | `null` | no |
| <a name="input_subnet_id"></a> [subnet\_id](#input\_subnet\_id) | OCID of the subnet in which nodes will be placed. | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_node_pool_id"></a> [node\_pool\_id](#output\_node\_pool\_id) | OCID of the OKE node pool. |
| <a name="output_node_pool_nodes"></a> [node\_pool\_nodes](#output\_node\_pool\_nodes) | List of nodes in the node pool with their IPs and lifecycle states. |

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
- feat: add oci/oke_node_pool module<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix: address checkov failures and update terraform docs<br><br>- oke_cluster: add admission_controller_options (CKV2_OCI_6 pod security policy)<br>- oke_node_pool: add is_pv_encryption_in_transit_enabled=true (CKV_OCI_13 boot volume encryption)<br>- .checkov.yml: skip CKV_OCI_17 (stateless caller-configurable) and CKV2_OCI_8 (NSG caller-supplied)<br>- README.md: regenerate terraform-docs for k3s_cluster, oke_cluster, oke_node_pool<br><br>Co-Authored-By: Claude Sonnet <noreply@anthropic.com>
- fix: address PR review comments<br><br>- oci/k3s_cluster: expose ssh_extra_args variable, fix replayable=false, split server/agent playbooks<br>- oci/k3s_cluster: use path.module without abspath<br>- oci/k3s_cluster: change ssh_user default to opc (Oracle Linux default user)<br>- oci/oke_cluster: default is_pod_security_policy_enabled to false (PSP removed in K8s 1.25)<br>- oci/oke_node_pool: remove E2.1.Micro from OKE shape validation; document AD placement<br>- oci/network_security_group: remove unused destination from ingress_rules type, source from egress_rules<br>- examples/free-tier-k3s-cluster: add allowed_mgmt_cidrs variable, fix ssh_user to opc, warn on TLS key in state<br>- examples/free-tier-kubernetes-oke: use oci_core_services data source instead of hard-coded IAD label<br><br>Co-Authored-By: Claude Sonnet <noreply@anthropic.com>