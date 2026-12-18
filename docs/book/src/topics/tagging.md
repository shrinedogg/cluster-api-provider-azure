# Tags

Cluster API Provider Azure (CAPZ) applies a small set of well-known Azure Resource Manager
tags to the resources it creates and manages. This page is a documented inventory of those
tags: which resources carry them, which values they hold, and which resource types carry no
CAPZ tags at all.

The intent is to give external tooling a stable contract to read. Tooling that needs to
enumerate the resources belonging to a cluster — for teardown, or for orphan-resource sweeps
— can enumerate by tag instead of inferring ownership from resource names or from the shape
of a cluster.

This page documents what the code does at the baseline stated below. It does **not** promise
that every orphaned resource can be found and safely deleted by tag; see *Limits of this
contract*, below.

## Baseline

This contract is documented against upstream `main` at commit `6301692d8` (current as of
2026-12-18, post-`v1.28.1`). The rows below describe behavior at that baseline; no
per-resource-type release numbers are given, and none should be inferred from them.

## Tag scheme

Every CAPZ-owned tag key is defined in `api/v1beta1/tags.go`.

| Key | Values | Meaning |
|---|---|---|
| `sigs.k8s.io_cluster-api-provider-azure_` | — | Provider prefix constant (`NameAzureProviderPrefix`), shared by all CAPZ tag keys below. |
| `sigs.k8s.io_cluster-api-provider-azure_cluster_<clusterName>` | `owned`, `shared` | Cluster ownership tag. `owned` means CAPZ created and manages the resource. `shared` means the resource pre-existed the cluster and was adopted into it. |
| `sigs.k8s.io_cluster-api-provider-azure_role` | for example `common`, `control-plane`, `node`, `bastion`, `apiserver` | Optional role of the resource within the cluster. |
| `Name` | resource name | The literal `Name` tag, carrying the Azure resource name. |

`Build()` applies tags in a fixed order: user-supplied `Additional` tags are copied first,
then the cluster tag is always stamped with the lifecycle value, then the optional role tag,
then the optional `Name` tag.

Every `infrav1.Build()` caller on `main` passes `Lifecycle: owned`, so every resource that
CAPZ stamps carries `sigs.k8s.io_cluster-api-provider-azure_cluster_<clusterName>` = `owned`.
`shared` is never stamped by code: it exists as an API constant and appears only in the
adoption flow, where the *user* applies the tag themselves. See
[Adopting clusters](../managed/adopting-clusters.md).

**Note:** the key `sigs.k8s.io_cluster-api-provider-azure_spec-version-hash` is defined in
`api/v1beta1/tags.go` but is stamped by no caller on this baseline, so it is not part of the
applied contract documented here.

**Note:** on virtual machines and virtual machine scale sets only, CAPZ additionally stamps
the in-tree Azure cloud provider tag `kubernetes.io_cluster_<clusterName>` = `owned` (see
`azure/scope/machine.go` and `azure/scope/machinepool.go`). No other resource type receives
this tag.

## Deployment models

CAPZ supports three deployment models, and tag coverage differs between them. The three are
documented separately below.

### Model 1 of 3: Self-managed (IaaS)

In the self-managed model, CAPZ provisions the infrastructure directly. All 16 `Build()` call
sites below are stamped with the cluster tag
`sigs.k8s.io_cluster-api-provider-azure_cluster_<clusterName>` = `owned`. A `—` in the *Role
tag* column means the resource carries no role tag.

| Resource type | Spec file | Role tag | `Name` tag | User `additionalTags` merged | Notes |
|---|---|---|---|---|---|
| Resource group | `azure/services/groups/spec.go` | `common` | yes | yes | |
| Virtual network | `azure/services/virtualnetworks/spec.go` | `common` | yes | yes | |
| Network security group | `azure/services/securitygroups/spec.go` | — | yes | yes | |
| Route table | `azure/services/routetables/spec.go` | — | yes | yes | |
| NAT gateway | `azure/services/natgateways/spec.go` | — | yes | yes | |
| Load balancer | `azure/services/loadbalancers/spec.go` | one of `apiserver`, `apiserver-internal`, `nodeOutbound`, `controlPlaneOutbound`, depending on the load balancer's role | no | yes | |
| Public IP | `azure/services/publicips/spec.go` | — | yes | yes | |
| Network interface | `azure/services/networkinterfaces/spec.go` | — | yes | yes | |
| Availability set | `azure/services/availabilitysets/spec.go` | `common` | yes | yes | |
| Azure Bastion host | `azure/services/bastionhosts/spec.go` | `bastion` | yes | no | |
| Private endpoint | `azure/services/privateendpoints/spec.go` | — | yes | yes | |
| Private link service | `azure/services/privatelinks/spec.go` | — | yes | yes | |
| Virtual machine scale set | `azure/services/scalesets/spec.go` | `node` | yes | yes | also `kubernetes.io_cluster_<clusterName>` = `owned` |
| Virtual machine | `azure/services/virtualmachines/spec.go` | `control-plane` or `node` | yes | yes | also `kubernetes.io_cluster_<clusterName>` = `owned` |
| Private DNS zone | `azure/services/privatedns/zone_spec.go` | — | no | yes | |
| Private DNS zone virtual network link | `azure/services/privatedns/link_spec.go` | — | no | yes | |

#### Types that are not tagged by CAPZ

No tags are applied to the following resource types on the self-managed path:

- **Subnets** (`azure/services/subnets/spec.go`) — Azure supports subnet tags, but CAPZ
  applies none.
- **Managed disks** (`azure/services/disks/spec.go`).
- **Virtual network peerings** (`azure/services/vnetpeerings/`).
- **Virtual machine extensions** (`azure/services/vmextensions/`).

Individual virtual machine scale set **instances inherit the VMSS tags**, so they are covered
indirectly rather than stamped directly.

#### Types that cannot carry tags at all

- **Inbound NAT rules.**
- **Role assignments.**

These are out of scope for tag-based enumeration because the Azure platform cannot carry the
tags in the first place.

### Model 2 of 3: AzureManaged

In the AzureManaged model, CAPZ drives AKS on the cluster's behalf through
`AzureManagedControlPlane`, `AzureManagedCluster`, and `AzureManagedMachinePool`.

| Resource type | Spec file | Role tag | `Name` tag | User tags merged | Notes |
|---|---|---|---|---|---|
| ASO `ManagedCluster` (reconciled by `AzureManagedControlPlane`) | `azure/services/managedclusters/spec.go` | `common` | yes | yes (`AzureManagedControlPlane.spec.additionalTags`, merged via ASO `reconcileTags`) | carries the cluster tag = `owned` |
| ASO `ManagedClustersAgentPool` (reconciled by `AzureManagedMachinePool`) | `azure/services/agentpools/spec.go` | none | none | user `spec.additionalTags` only | **known gap:** no cluster tag and no role tag |

`AzureManagedCluster` is the CAPI-facing marker custom resource that watches the ASO
`ManagedCluster`; the tags above are applied to the ASO object by
`azure/services/managedclusters`.

For this model, `owned` and `shared` behave as described in *Tag scheme*: the ASO
`ManagedCluster` is stamped `owned` by CAPZ, `shared` is never stamped by code, and user
adoption tags are separate from the contract above. Note that adoption does not depend on
tags — as documented in [Adopting clusters](../managed/adopting-clusters.md), "Managed Cluster
and Agent Pool resources do not need this tag in order to be adopted."

#### Agent pools: a current gap

`AzureManagedMachinePool` builds its ASO spec in `azure/services/agentpools/spec.go`, where
the pool's tags are taken from user input only (`agentPool.Spec.Tags = s.AdditionalTags`).
The agent pool therefore receives **only the user's tags** — no cluster tag and no role tag.
Tag-based enumeration of agent pools by cluster tag will not find them today.

This is a gap in the current contract, not something this page changes. Whether it should be
filled by tagging the ASO spec is an open maintainer question, raised in #6694 and answered
only after maintainer agreement.

#### How AKS propagates tags

Per Microsoft's documentation
([Use tags with AKS](https://learn.microsoft.com/en-us/azure/aks/use-tags),
[AKS FAQ](https://learn.microsoft.com/en-us/azure/aks/faq)):

- **Cluster-level tags** apply to all cluster-related resources, **including the `MC_*` node
  resource group, but not the node pools.**
- **Node-pool tags** apply to the node pool, its virtual machine scale set, and each VMSS
  instance.
- In both cases, the operation **overwrites pre-existing tag values** on the affected
  resources.

The default node resource group is named `MC_<resourcegroup>_<clustername>_<location>`. AKS
deletes the node resource group, and all resources in it, together with the cluster.

**Warning:** never modify the Azure-created `aks-managed` or `k8s-azure` tags on resources
under the node resource group. From the AKS FAQ:

> "Azure-created tags ... For AKS, there are the `aks-managed` and `k8s-azure` tags.
> Modifying any Azure-created tags on resources under the node resource group ... breaks the
> service-level objective (SLO)."

### Model 3 of 3: AzureASOManaged (ASOAPI)

In the AzureASOManaged model, the ASO resource specs are embedded in the CAPZ specs
(`AzureASOManagedCluster`, `AzureASOManagedControlPlane`, `AzureASOManagedMachinePool`).
There are **zero `infrav1.Build()` references** on this path: CAPZ injects no ownership tags
onto user-embedded specs.

The tags on ASOAPI resources are exactly the tags the user puts in the embedded spec — full
stop. Nothing in the tag scheme above is added, and no cluster tag is stamped.

The ASOAPI feature gate is GA and enabled by default. As stated in
[ASO-managed clusters](../managed/asomanagedcluster.md), it "is enabled by default and can be
disabled with the `ASOAPI` feature flag (set by the `EXP_ASO_API` environment variable)".

## Reference point: Cluster API Provider AWS

CAPA defines a tag scheme of the same shape in
[`api/v1beta1/tags.go`](https://github.com/kubernetes-sigs/cluster-api-provider-aws/blob/main/api/v1beta1/tags.go):
a provider prefix, a cluster ownership key with `owned`/`shared` values, and a role key. The
two providers are therefore comparable at the level of tag *shape*; the concrete key names
and the per-resource coverage differ.

## Limits of this contract

This page documents tag coverage. It does **not** promise that every orphan can be found and
safely deleted by tag. As the maintainer guidance for this work puts it: "We can document tag
coverage without promising that every orphan can be found and safely deleted by tag."

Concretely:

- Resource types listed as untagged, or as unable to carry tags, are not reachable by a
  tag-only enumeration.
- AKS-side propagation is governed by Microsoft's service behavior, not by CAPZ.
- Tag values can be overwritten by out-of-band operations, including the AKS propagation
  described above.

For untagged types, the fallback is name-based reasoning rather than tags: derive the expected
resource name from the cluster name and the resource's role, and — for AKS-created resources
under the node resource group — use the `MC_<resourcegroup>_<clustername>_<location>` naming
pattern.

For background, `docs/proposals/20230123-azure-service-operator.md` lists the ASO-adopted
types that carried no tags (agent pools, disks, inbound NAT rules, managed clusters, role
assignments, subnets, virtual machine extensions, and virtual network peerings); that list is
consistent with the untagged types documented above.

## Open questions

Whether this documented contract is additive-only (that the listed tags are present from the
stated baseline forward and never removed, while new tags may still be added), which tag
namespace should be considered stable for sweep-oriented tooling, and whether tagging the ASO
agent-pool spec is the right lever for node-pool tag propagation are open maintainer
questions raised in #6694. This page does not assume answers to any of them.

## Non-goals

- There is no automated orphan-sweep tool in this repository. External tooling (for example
  krops) consumes this contract.
- There is no change to the normal cluster deletion flow.
- The `clusterctl move` discovery gap for inline ASO resources (#6658) is out of scope.
- Resource types that cannot carry tags on the Azure side are out of scope, beyond being
  listed above.
