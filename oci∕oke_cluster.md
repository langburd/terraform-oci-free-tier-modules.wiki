# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_oke_cluster" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/oke_cluster/v2.0.0"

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
| [oci_containerengine_cluster.this](https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/containerengine_cluster) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_cluster_defined_tags"></a> [cluster\_defined\_tags](#input\_cluster\_defined\_tags) | (Optional) (Updatable) Defined tags for the OKE cluster. | `map(string)` | `{}` | no |
| <a name="input_cluster_freeform_tags"></a> [cluster\_freeform\_tags](#input\_cluster\_freeform\_tags) | (Optional) (Updatable) Free-form tags for the OKE cluster. | `map(string)` | `{}` | no |
| <a name="input_cluster_name"></a> [cluster\_name](#input\_cluster\_name) | (Required) A user-friendly name for the OKE cluster. | `string` | n/a | yes |
| <a name="input_cluster_type"></a> [cluster\_type](#input\_cluster\_type) | (Optional) The type of OKE cluster. Either BASIC\_CLUSTER or ENHANCED\_CLUSTER. | `string` | `"BASIC_CLUSTER"` | no |
| <a name="input_cni_type"></a> [cni\_type](#input\_cni\_type) | (Optional) The CNI type for the OKE cluster. Either FLANNEL\_OVERLAY or OCI\_VCN\_IP\_NATIVE. | `string` | `"FLANNEL_OVERLAY"` | no |
| <a name="input_compartment_id"></a> [compartment\_id](#input\_compartment\_id) | (Required) The OCID of the compartment in which to create the OKE cluster. | `string` | n/a | yes |
| <a name="input_endpoint_is_public_ip_enabled"></a> [endpoint\_is\_public\_ip\_enabled](#input\_endpoint\_is\_public\_ip\_enabled) | (Optional) Whether the Kubernetes API endpoint is assigned a public IP address. | `bool` | `true` | no |
| <a name="input_endpoint_nsg_ids"></a> [endpoint\_nsg\_ids](#input\_endpoint\_nsg\_ids) | (Optional) List of NSG OCIDs to associate with the Kubernetes API endpoint. | `list(string)` | `[]` | no |
| <a name="input_endpoint_subnet_id"></a> [endpoint\_subnet\_id](#input\_endpoint\_subnet\_id) | (Required) The OCID of the subnet for the Kubernetes API endpoint. | `string` | n/a | yes |
| <a name="input_is_kubernetes_dashboard_enabled"></a> [is\_kubernetes\_dashboard\_enabled](#input\_is\_kubernetes\_dashboard\_enabled) | (Optional) Whether the Kubernetes Dashboard add-on is enabled. | `bool` | `false` | no |
| <a name="input_is_pod_security_policy_enabled"></a> [is\_pod\_security\_policy\_enabled](#input\_is\_pod\_security\_policy\_enabled) | (Optional) Whether pod security policy admission controller is enabled. PSP was removed in Kubernetes 1.25+; leave as false unless using an older cluster version. | `bool` | `false` | no |
| <a name="input_kubernetes_version"></a> [kubernetes\_version](#input\_kubernetes\_version) | (Required) The Kubernetes version to use for the OKE cluster (e.g. v1.32.1). | `string` | n/a | yes |
| <a name="input_pods_cidr"></a> [pods\_cidr](#input\_pods\_cidr) | (Optional) CIDR block for pods in the Kubernetes cluster. | `string` | `"10.244.0.0/16"` | no |
| <a name="input_service_lb_subnet_ids"></a> [service\_lb\_subnet\_ids](#input\_service\_lb\_subnet\_ids) | (Optional) List of subnet OCIDs for Kubernetes service load balancers. | `list(string)` | `[]` | no |
| <a name="input_services_cidr"></a> [services\_cidr](#input\_services\_cidr) | (Optional) CIDR block for Kubernetes services. | `string` | `"10.96.0.0/16"` | no |
| <a name="input_vcn_id"></a> [vcn\_id](#input\_vcn\_id) | (Required) The OCID of the VCN in which to create the OKE cluster. | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_cluster_endpoints"></a> [cluster\_endpoints](#output\_cluster\_endpoints) | OKE cluster API endpoints. |
| <a name="output_cluster_id"></a> [cluster\_id](#output\_cluster\_id) | OCID of the OKE cluster. |
| <a name="output_cluster_kubernetes_version"></a> [cluster\_kubernetes\_version](#output\_cluster\_kubernetes\_version) | Kubernetes version of the OKE cluster. |
| <a name="output_cluster_state"></a> [cluster\_state](#output\_cluster\_state) | Lifecycle state of the OKE cluster. |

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
- feat: add oci/oke_cluster module<br><br>Adds an OKE (Oracle Kubernetes Engine) cluster module with support for<br>BASIC/ENHANCED cluster types, FLANNEL/VCN-native CNI, configurable<br>endpoint visibility, and 7 native Terraform tests.<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix: address checkov failures and update terraform docs<br><br>- oke_cluster: add admission_controller_options (CKV2_OCI_6 pod security policy)<br>- oke_node_pool: add is_pv_encryption_in_transit_enabled=true (CKV_OCI_13 boot volume encryption)<br>- .checkov.yml: skip CKV_OCI_17 (stateless caller-configurable) and CKV2_OCI_8 (NSG caller-supplied)<br>- README.md: regenerate terraform-docs for k3s_cluster, oke_cluster, oke_node_pool<br><br>Co-Authored-By: Claude Sonnet <noreply@anthropic.com>
- fix: address PR review comments<br><br>- oci/k3s_cluster: expose ssh_extra_args variable, fix replayable=false, split server/agent playbooks<br>- oci/k3s_cluster: use path.module without abspath<br>- oci/k3s_cluster: change ssh_user default to opc (Oracle Linux default user)<br>- oci/oke_cluster: default is_pod_security_policy_enabled to false (PSP removed in K8s 1.25)<br>- oci/oke_node_pool: remove E2.1.Micro from OKE shape validation; document AD placement<br>- oci/network_security_group: remove unused destination from ingress_rules type, source from egress_rules<br>- examples/free-tier-k3s-cluster: add allowed_mgmt_cidrs variable, fix ssh_user to opc, warn on TLS key in state<br>- examples/free-tier-kubernetes-oke: use oci_core_services data source instead of hard-coded IAD label<br><br>Co-Authored-By: Claude Sonnet <noreply@anthropic.com>