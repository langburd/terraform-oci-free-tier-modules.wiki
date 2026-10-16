# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "oci_k3s_cluster" {
  source = "git::https://github.com/langburd/terraform-oci-free-tier-modules.git?ref=oci/k3s_cluster/v1.0.3"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.14 |
| <a name="requirement_ansible"></a> [ansible](#requirement\_ansible) | ~> 1.4 |
| <a name="requirement_random"></a> [random](#requirement\_random) | >= 3.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_ansible"></a> [ansible](#provider\_ansible) | ~> 1.4 |
| <a name="provider_random"></a> [random](#provider\_random) | >= 3.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [ansible_playbook.k3s_agent](https://registry.terraform.io/providers/ansible/ansible/latest/docs/resources/playbook) | resource |
| [ansible_playbook.k3s_server](https://registry.terraform.io/providers/ansible/ansible/latest/docs/resources/playbook) | resource |
| [random_password.k3s_token](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/password) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_agent_ips"></a> [agent\_ips](#input\_agent\_ips) | List of public IP addresses for K3s agent (worker) nodes. | `list(string)` | `[]` | no |
| <a name="input_api_endpoint"></a> [api\_endpoint](#input\_api\_endpoint) | API endpoint for the K3s cluster. Defaults to the first server IP. | `string` | `null` | no |
| <a name="input_extra_agent_args"></a> [extra\_agent\_args](#input\_extra\_agent\_args) | Additional arguments to pass to k3s agent. | `string` | `""` | no |
| <a name="input_extra_server_args"></a> [extra\_server\_args](#input\_extra\_server\_args) | Additional arguments to pass to k3s server. | `string` | `""` | no |
| <a name="input_k3s_ansible_path"></a> [k3s\_ansible\_path](#input\_k3s\_ansible\_path) | Path to the k3s-ansible directory containing playbooks. | `string` | `""` | no |
| <a name="input_k3s_version"></a> [k3s\_version](#input\_k3s\_version) | K3s version to install. Must start with 'v' (e.g. 'v1.35.3+k3s1'). | `string` | `"v1.35.3+k3s1"` | no |
| <a name="input_server_ips"></a> [server\_ips](#input\_server\_ips) | List of public IP addresses for K3s server (control plane) nodes. At least one required. | `list(string)` | n/a | yes |
| <a name="input_ssh_extra_args"></a> [ssh\_extra\_args](#input\_ssh\_extra\_args) | Additional SSH arguments passed to Ansible. Defaults to disabling host key checking for initial provisioning. Set to '' or override for stricter security in trusted environments. | `string` | `"-o StrictHostKeyChecking=no"` | no |
| <a name="input_ssh_private_key_path"></a> [ssh\_private\_key\_path](#input\_ssh\_private\_key\_path) | Path to the SSH private key file for connecting to K3s nodes. | `string` | n/a | yes |
| <a name="input_ssh_user"></a> [ssh\_user](#input\_ssh\_user) | SSH username to connect to K3s nodes. Oracle Linux images use 'opc'; Ubuntu images use 'ubuntu'. | `string` | `"opc"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_api_endpoint"></a> [api\_endpoint](#output\_api\_endpoint) | Public IP of the K3s server node (API endpoint). |
| <a name="output_k3s_token"></a> [k3s\_token](#output\_k3s\_token) | K3s cluster token (sensitive). Used to join additional nodes. |
| <a name="output_kubeconfig_command"></a> [kubeconfig\_command](#output\_kubeconfig\_command) | SSH command to retrieve the kubeconfig from the K3s server. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.3` (2026-06-20)

- :twisted_rightwards_arrows:**[PR #51](https://github.com/langburd/terraform-oci-free-tier-modules/pull/51)** - fix(vcn): gate Service Gateway route on public RT behind opt-in flag
- fix(vcn): gate Service Gateway route on public RT behind opt-in flag<br><br>OCI rejects a route table that contains both an Internet Gateway route<br>and a Service Gateway route for 'All Services in Oracle Services Network'.<br>Previously, create_service_gateway=true always added the SGW route to<br>both the public and private route tables, causing a 400-InvalidParameter<br>on apply.<br><br>Fix: add add_service_gateway_to_public_rt (default false) to guard the<br>dynamic block in the public route table. The private route table is<br>unaffected — its SGW route is always added when create_service_gateway=true.<br>Existing callers are not broken by this change (the default suppresses<br>what was previously an always-applied but invalid rule).

## `v1.0.2` (2026-04-05)

- :twisted_rightwards_arrows:**[PR #45](https://github.com/langburd/terraform-oci-free-tier-modules/pull/45)** - fix: resolve terraform plan errors (sensitive outputs, count, for_each)
- fix: resolve terraform plan errors across three examples<br><br>- Add sensitive = true to compute_public_ip output in free-tier-arm-server<br>  and free-tier-compute-stack, and to server_ip, agent_ips, kubeconfig_command<br>  in free-tier-k3s-cluster (all reference sensitive compute module outputs)<br>- Replace count = var.instance_id != null ? 1 : 0 in oci/block_volume with<br>  a static create_attachment boolean so the count is known at plan time;<br>  update callers and tests accordingly<br>- Replace for_each = toset(var.server_ips/agent_ips) in oci/k3s_cluster with<br>  index-keyed maps so for_each keys are known at plan time<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix: mark k3s_cluster api_endpoint and kubeconfig_command outputs as sensitive<br><br>api_endpoint and kubeconfig_command derive from server_ips, which callers<br>populate from compute module outputs marked sensitive = true. Without this,<br>Terraform raises "Output refers to sensitive values" at the module boundary.<br><br>Also adds with_agent_nodes test run to verify index-keyed for_each behavior<br>on agent_ips (required by CLAUDE.md: custom-inputs run per module).<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

## `v1.0.1` (2026-04-05)

- :twisted_rightwards_arrows:**[PR #42](https://github.com/langburd/terraform-oci-free-tier-modules/pull/42)** - chore: dev experience improvements, skill scaffolding, block_volume fix, README update
- chore: add dev experience skills, fix block_volume test, update README<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

## `v1.0.0` (2026-04-04)

- :twisted_rightwards_arrows:**[PR #41](https://github.com/langburd/terraform-oci-free-tier-modules/pull/41)** - feat: Kubernetes on OCI Free Tier (NSG, security_list, OKE cluster/node_pool, K3s)
- feat: add oci/k3s_cluster module with k3s-ansible vendor<br><br>Composite module that deploys K3s on pre-provisioned OCI instances<br>using the ansible/ansible provider's ansible_playbook resource with<br>for_each per host. Vendors k3s-io/k3s-ansible as a git submodule.<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- fix: address PR review comments<br><br>- oci/k3s_cluster: expose ssh_extra_args variable, fix replayable=false, split server/agent playbooks<br>- oci/k3s_cluster: use path.module without abspath<br>- oci/k3s_cluster: change ssh_user default to opc (Oracle Linux default user)<br>- oci/oke_cluster: default is_pod_security_policy_enabled to false (PSP removed in K8s 1.25)<br>- oci/oke_node_pool: remove E2.1.Micro from OKE shape validation; document AD placement<br>- oci/network_security_group: remove unused destination from ingress_rules type, source from egress_rules<br>- examples/free-tier-k3s-cluster: add allowed_mgmt_cidrs variable, fix ssh_user to opc, warn on TLS key in state<br>- examples/free-tier-kubernetes-oke: use oci_core_services data source instead of hard-coded IAD label<br><br>Co-Authored-By: Claude Sonnet <noreply@anthropic.com>
- fix: address code review issues and fix CI failures<br><br>- fix: rename creates_micro_node_pool to rejects_e2micro_node_shape with expect_failures<br>- fix: add missing rejection test runs for all validation blocks in oke_cluster and oke_node_pool<br>- fix: iterate over allowed_mgmt_cidrs list instead of silently using [0] only<br>- fix: move ssh_private_key_path before optional variables in k3s_cluster<br>- fix: update README provider versions from resolved to constraint strings<br>- fix: add CKV2_OCI_6 skip to .checkov.yml (PSP removed in K8s 1.25+)<br><br>Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>