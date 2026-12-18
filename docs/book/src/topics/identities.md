# Supported Identity methods

Identities are used on the management cluster and the VMs/clusters/workloads which get provisioned by the management cluster.
Also see relevant [identities use cases](identities-use-cases.md), [Azure Active Directory integration](aad-integration.md), and [Multi-tenancy](multitenancy.md) pages.

## Deprecated Identity Types

<aside class="note warning">
<h1> Warning </h1>
The ability to set credentials using environment variables has been removed. Instead, use <code class="hjls">AzureClusterIdentity</code> as described below.
</aside>

<aside class="note warning">
<h1> Warning </h1>
The identity type <code class="hjls">ManualServicePrincipal</code> has been deprecated because it is now identical to <code class="hjls">ServicePrincipal</code> and therefore redundant. None of the identity types use AAD Pod Identity any longer.
</aside>

For details on the deprecated identity types, [see this page](multitenancy.md#deprecated-identity-types).

## Workload Identity (Recommended)

Follow this [link](./workload-identity.md) for a quick start guide on setting up workload identity.

Once you've set up the management cluster with the workload identity (see link above), the corresponding values should be used to create an `AzureClusterIdentity` resource. Create an `azure-cluster-identity.yaml` file with the following content:

```yaml
apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
kind: AzureClusterIdentity
metadata:
  name: cluster-identity
spec:
  type: WorkloadIdentity
  tenantID: <your-tenant-id>
  clientID: <your-client-id>
  allowedNamespaces:
    list:
    - <cluster-namespace>
```

## Service Principal

Service Principal identity uses the service principal's `clientSecret` in a Kubernetes Secret. To use this type of identity, set the identity type as `ServicePrincipal` in `AzureClusterIdentity`. For example,

```yaml
apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
kind: AzureClusterIdentity
metadata:
  name: example-identity
  namespace: default
spec:
  type: ServicePrincipal
  tenantID: <azure-tenant-id>
  clientID: <client-id-of-SP-identity>
  clientSecret: {"name":"<secret-name-for-client-password>","namespace":"default"}
  allowedNamespaces:
    list:
    - <cluster-namespace>
```

Deploy this resource to your cluster:
```bash
kubectl apply -f azure-cluster-identity.yaml
```

A Kubernetes Secret should also be created to store the client password:

```bash
kubectl create secret generic "${AZURE_CLUSTER_IDENTITY_SECRET_NAME}" --from-literal=clientSecret="${AZURE_CLIENT_SECRET}"
```

The resulting Secret should look similar to the following example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: <secret-name-for-client-password>
type: Opaque
data:
  clientSecret: <client-secret-of-SP-identity>
```

## Service Principal With Certificate

Once a new SP Identity is created in Azure, the corresponding values should be used to create an `AzureClusterIdentity` resource:

```yaml
apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
kind: AzureClusterIdentity
metadata:
  name: example-identity
  namespace: default
spec:
  type: ServicePrincipalCertificate
  tenantID: <azure-tenant-id>
  clientID: <client-id-of-SP-identity>
  clientSecret: {"name":"<secret-name-for-client-password>","namespace":"default"}
  allowedNamespaces:
    list:
    - <cluster-namespace>
```

The Secret holds the certificate and its private key under the `certificate` key, and, for a password-protected PKCS#12 file, the password under the `password` key. CAPZ and Azure Service Operator (ASO) both read these keys.

To use a PKCS#12 (`.pfx`) file with a password, convert the PEM file as follows:

```bash
openssl pkcs12 -export -in fileWithCertAndPrivateKey.pem -out ad-sp-cert.pfx -passout pass:<password> \
  -certpbe PBE-SHA1-3DES -keypbe PBE-SHA1-3DES -macalg sha1
```

The `-certpbe`, `-keypbe` and `-macalg` options are required with OpenSSL 3 and later, whose default PKCS#12 encryption the Azure SDK cannot read.

Create a k8s secret with the certificate and password:

```bash
kubectl create secret generic "${AZURE_CLUSTER_IDENTITY_SECRET_NAME}" --from-file=certificate=ad-sp-cert.pfx --from-literal=password=<password>
```

The resulting Secret should look similar to the following example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: <secret-name-for-client-password>
type: Opaque
data:
  certificate: CERTIFICATE
  password: PASSWORD
```

To use the PEM file directly instead, store it without a password: `--from-file=certificate=fileWithCertAndPrivateKey.pem`. The private key in the PEM file must not be encrypted.

#### Reading the certificate from a file (`certPath`)

Referencing a Secret with `clientSecret`, as shown above, is the recommended way to provide the certificate.

Alternatively, `certPath` can point to a certificate file on the CAPZ controller manager's filesystem. Because anyone who can create or edit an `AzureClusterIdentity` controls `certPath`, CAPZ only reads it from directories that the operator explicitly allows with the `--identity-cert-path-allowed-dirs` controller manager flag. This flag is unset by default, which disables `certPath`:

- With the flag unset, the webhook rejects new identities that set `certPath`, and the controllers refuse to read `certPath` from existing identities.
- `--identity-cert-path-allowed-dirs` takes absolute directory paths without `..`. No listed directory may be inside another one; to allow a directory tree, list only its top directory.
- `certPath` must be an absolute path inside one of the allowed directories, and must not contain `..`.
- Symlinks under an allowed directory must be relative, and must stay inside that directory at every hop, as in a Kubernetes Secret volume. A `certPath` that goes through an absolute symlink, even one pointing to a file inside the directory, or through a symlink that leaves the directory, is rejected as not allowed, whether or not the link's target exists.
- The file must be a regular file of at most 1 MiB, holding the certificate and an unencrypted private key in PEM format, because `certPath` has no password setting.
- An existing identity whose stored `certPath` is not allowed can still be updated (the webhook returns a warning), so that it can be switched to `clientSecret` or moved into an allowed directory.
- When the ASO credential controller finds a `certPath` that is not allowed, it records a `CertPathNotAllowed` warning event and deletes the CAPZ-owned `<cluster-name>-aso-secret` Secret, because that Secret may hold a file copied from that path by an earlier CAPZ version. The Secret is created again once the identity is fixed. While the `Cluster` or its infrastructure object is paused, the event is still recorded but the deletion waits until it is unpaused.
- When an allowed `certPath` cannot be read, for example because the file does not exist yet, the controllers return an error and retry, and the existing ASO Secret is kept.

To use `certPath`, mount the certificate into the controller manager from a source you control, and allow only that directory. For example, patch the `capz-controller-manager` Deployment:

```yaml
spec:
  template:
    spec:
      containers:
      - name: manager
        args:
        # ...keep the existing args...
        - --identity-cert-path-allowed-dirs=/etc/capz/identity-certs
        volumeMounts:
        - name: identity-certs
          mountPath: /etc/capz/identity-certs
          readOnly: true
      volumes:
      - name: identity-certs
        secret:
          secretName: <secret-with-the-certificate>
```

Then refer to the file in the `AzureClusterIdentity`:

```yaml
apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
kind: AzureClusterIdentity
metadata:
  name: example-identity
  namespace: default
spec:
  type: ServicePrincipalCertificate
  tenantID: <azure-tenant-id>
  clientID: <client-id-of-SP-identity>
  certPath: /etc/capz/identity-certs/<file-name>
  allowedNamespaces:
    list:
    - <cluster-namespace>
```

<aside class="note warning">

<h1> Warning </h1>

Only allow directories that contain certificates meant for `AzureClusterIdentity` objects. Never allow a directory that holds other credentials, such as `/var/run/secrets`, because every user who can write an `AzureClusterIdentity` can make CAPZ use any file in an allowed directory and copy it into a Secret in the cluster's namespace.

</aside>

#### Upgrading identities that use `certPath`

CAPZ versions with `--identity-cert-path-allowed-dirs` refuse `certPath` as soon as the controller starts, unless the flag allows it, and the controller will delete the CAPZ-owned ASO Secret of each cluster that uses such an identity. To avoid this, before upgrading, make one of the following changes:

**Move the certificate into a Secret (recommended).** Do this before upgrading:

1. Create a Secret holding the certificate and its unencrypted private key, in PEM format, under both the `certificate` and `clientSecret` keys:

   ```bash
   kubectl create secret generic "${AZURE_CLUSTER_IDENTITY_SECRET_NAME}" \
     --from-file=certificate=fileWithCertAndPrivateKey.pem \
     --from-file=clientSecret=fileWithCertAndPrivateKey.pem
   ```

   Older CAPZ versions authenticate with the `clientSecret` key but copy the `certificate` key into the ASO Secret, so both are needed until the upgrade is done. Don't switch to a password-protected PKCS#12 file yet: older versions ignore the `password` key when CAPZ itself authenticates.
2. Reference the Secret and remove `certPath` in the same update. `certPath` takes precedence over `clientSecret` while it is set.

   ```bash
   kubectl patch azureclusteridentity <identity-name> -n <identity-namespace> --type=merge \
     -p '{"spec":{"certPath":null,"clientSecret":{"name":"<secret-name>","namespace":"<secret-namespace>"}}}'
   ```

3. Check that the clusters using the identity still reconcile, then upgrade CAPZ.
4. Optionally, remove the `clientSecret` key from the Secret after the upgrade. You must remove it before switching to a password-protected PKCS#12 file, because CAPZ uses a non-empty `clientSecret` key in preference to `certificate` and `password`.

**Keep using `certPath`.** Mount the certificate into a directory that holds only `AzureClusterIdentity` certificates, as shown above, and make `certPath` point into it. Add `--identity-cert-path-allowed-dirs` in the same rollout that updates the controller manager image: older versions don't recognize the flag and exit at startup. Tools that replace the Deployment from the release manifests on upgrade, such as `clusterctl upgrade`, drop a manual patch; until it is applied again, the controllers refuse `certPath` and delete the ASO Secret, which is created again once the patch is back. To avoid that gap, move the certificate into a Secret instead.

## User-Assigned Managed Identity

<aside class="note">

<h1> Note </h1>

This option is only available when the cluster is managed from a Kubernetes cluster running on Azure.

</aside>

#### Prerequisites

1. [Create](https://learn.microsoft.com/azure/active-directory/managed-identities-azure-resources/how-manage-user-assigned-managed-identities?pivots=identity-mi-methods-azp#create-a-user-assigned-managed-identity) a user-assigned managed identity in Azure.
2. [Create a role assignment](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/how-to-assign-access-azure-resource?pivots=identity-mi-access-portal#use-azure-rbac-to-assign-a-managed-identity-access-to-another-resource-using-the-azure-portal) to give the identity Contributor access to the Azure subscription where the workload cluster will be created.
3. Configure the identity on the management cluster nodes by adding it to each worker node VM. If using AKS as the management cluster see [these instructions](https://learn.microsoft.com/azure/aks/use-managed-identity).

#### Creating the AzureClusterIdentity

After a user-assigned managed identity is created in Azure and assigned to the management cluster, the corresponding values should be used to create an `AzureClusterIdentity` resource:

```yaml
apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
kind: AzureClusterIdentity
metadata:
  name: example-identity
  namespace: default
spec:
  type: UserAssignedMSI
  tenantID: <azure-tenant-id>
  clientID: <client-id-of-user-assigned-identity>
  allowedNamespaces:
    list:
    - <cluster-namespace>
```

### Assigning VM identities for cloud provider authentication (self-managed)

When using a user-assigned managed identity to create the workload cluster, a VM identity should also be assigned to each control plane machine in the workload cluster for Azure Cloud Provider to use. See [here](../self-managed/vm-identity.md#managed-identities) for more information.

## User-Assigned Identity Credentials

<aside class="note">

<h1> Note </h1>

This option is only available for 1st party Microsoft applications who have access to the msi data-plane.

</aside>

#### General
This authentication type is similar to user assigned managed identity authentication combined with client certificate
authentication. As a 1st party Microsoft application, one has access to pull a user assigned managed identity's backing
certificate information from the MSI data plane. Using this data, a user can authenticate to Azure Cloud.

#### Prerequisites
A JSON file with information from the user assigned managed identity. It should be in this format:
```json
        {
            "client_id": "0998...",
            "client_secret": "MIIKUA...",
            "client_secret_url": "https://control...",
            "tenant_id": "93b...",
            "object_id": "ae...",
            "resource_id": "/subscriptions/...",
            "authentication_endpoint": "https://login.microsoftonline.com/",
            "mtls_authentication_endpoint": "https://login.microsoftonline.com/",
            "not_before": "2025-02-07T13:29:00Z",
            "not_after": "2025-05-08T13:29:00Z",
            "renew_after": "2025-03-25T13:29:00Z",
            "cannot_renew_after": "2025-08-06T13:29:00Z"
        }
```

Note, the client secret should be a base64 encoded certificate.

The steps to get this information from the MSI data plane are as follows:
1. Make an unauthenticated GET or POST (no Authorization request headers) on the x-ms-identity-url received from ARM to get the token authority and, on older api versions, resource.
2. Get an Access Token from Azure AD using your Resource Provider applicationId and Certificate. The applicationId should match the one you added to your manifest. The response should give you an access token.
3. Perform a GET or POST to MSI on the same URL from earlier to get the Credentials using this bearer token.

#### Creating the AzureClusterIdentity

The corresponding values should be used to create an `AzureClusterIdentity` resource:

```yaml
apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
kind: AzureClusterIdentity
metadata:
  name: example-identity
  namespace: default
spec:
  type: UserAssignedIdentityCredential
  tenantID: <azure-tenant-id>
  clientID: <client-id-of-user-assigned-identity>
  userAssignedIdentityCredentialsPath: <path-to-JSON-file-with-mi-certifcate-information>
  userAssignedIdentityCredentialsCloudType: "public"
  allowedNamespaces:
    list:
    - <cluster-namespace>
```

## Azure CLI

<aside class="note warning">
<h1> Warning </h1>
CAPZ authenticates by running <code class="hjls">az</code> as the OS user of the controller process. There is no separate client ID or secret. Every cluster in an allowed namespace uses that same Azure login. An empty <code class="hjls">allowedNamespaces</code> object allows every namespace.
</aside>

AzureCLI is an opt-in mode for a local installer or controller process that already has an `az login` session. Do not use it for a persistent in-cluster production controller. For those controllers, use [Workload Identity](./workload-identity.md) (recommended) or a [Service Principal](#service-principal), consistent with [ASO's authentication guidance](https://azure.github.io/azure-service-operator/guide/authentication/). The published CAPZ image does not include Azure CLI. That limits where this mode works, but does not enforce this usage boundary.

The host must already have an `az login` session. The `clientID` property is unused for `AzureCLI` and may be omitted. Every other identity type must include the property, although the API accepts an empty string. `tenantID` is required by the `AzureClusterIdentity` schema. When a subscription is set, CAPZ does not also pass `tenantID` to `az account get-access-token`, because Azure CLI rejects `--tenant` and `--subscription` together. The subscription is `AzureCluster.spec.subscriptionID` or `AzureManagedControlPlane.spec.subscriptionID`. If that field is empty, CAPZ uses `AZURE_SUBSCRIPTION_ID`. If both are empty, CAPZ returns an error and does not create Azure clients.

```yaml
apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
kind: AzureClusterIdentity
metadata:
  name: example-identity
  namespace: default
spec:
  type: AzureCLI
  tenantID: <azure-tenant-id>
  allowedNamespaces:
    list:
    - <cluster-namespace>
```

This authenticates only CAPZ. Configure ASO separately. CAPZ does not create a per-cluster ASO Secret for this type.

With no namespace `aso-credential` Secret, CAPZ removes `serviceoperator.azure.com/credential-from` and ASO uses its global credential. CAPZ cannot inspect the global credential's subscription, so it does not verify that it matches the cluster. This is intentional; ASO may target a different subscription than CAPZ.

If an `aso-credential` Secret exists, ASO prefers it over the global credential and does not fall back when that Secret cannot be loaded. It must contain non-empty `AZURE_SUBSCRIPTION_ID`, `AZURE_TENANT_ID`, and `AZURE_CLIENT_ID`. The subscription must match the cluster spec subscription, or `AZURE_SUBSCRIPTION_ID` when the spec field is empty. CAPZ then removes `credential-from`.

On either of those successful paths, CAPZ deletes a CAPZ-owned leftover Secret. A user-managed Secret with the same name is left in place.

An incomplete Secret stops CAPZ reconciliation and leaves the ASO resource's `credential-from` annotation unchanged. An invalid namespace Secret does not cause ASO to use the global credential. On a subscription mismatch, CAPZ returns an error before changing the ASO resource's `credential-from` or `reconcile-policy` annotations. Ensure the namespace credential and cluster use the same subscription before retrying. If the namespace Secret is removed, CAPZ resumes the documented global-credential path; CAPZ cannot verify that global credential's subscription.

## Moving credential Secrets with `clusterctl move`

<aside class="note warning">
<h1> Warning </h1>
<code class="hjls">clusterctl move</code> deletes the namespaced objects it moves from the source management
cluster, including a credential Secret you labeled for the move. Labeling a Secret that other clusters,
identities, or ASO resources on the source still use removes the credential those workloads depend on.
</aside>

Credential Secrets are referenced by name, so they are not part of the Cluster's owner-reference set and do not
follow the cluster on their own. `clusterctl move` also discovers objects only in the namespace it runs against
(`--namespace`, or the current context's namespace), so a Secret in a different namespace is not considered at
all. You opt a Secret in the discovered namespace into the move set with the move label:

```bash
kubectl label secret <secret-name> -n <secret-namespace> clusterctl.cluster.x-k8s.io/move=true
```

The table below writes the label in its YAML form, `clusterctl.cluster.x-k8s.io/move: "true"`; `kubectl label`
takes the same label as `key=value`.

Two credential paths need this decision:

- The ASO Secret named by the `serviceoperator.azure.com/credential-from` annotation on inline ASO resources,
  such as the credential Secret from the stock `aks-aso` flavor at `templates/flavors/aks-aso/credentials.yaml`.
  That template already carries the label; a Secret you wrote yourself does not. See
  [Migrating a cluster with `clusterctl move`](aso.md#migrating-a-cluster-with-clusterctl-move).
- The Secret referenced by `AzureClusterIdentity.spec.clientSecret`, used by the `ServicePrincipal` and
  `ServicePrincipalCertificate` identity types. That path is walked through below.

The `AzureClusterIdentity` object itself is not owned by the Cluster either: it follows the cluster only when it
carries a move label (the stock `aks` cluster template, for example, labels its identity
`clusterctl.cluster.x-k8s.io/move-hierarchy: "true"`). The same dedicated-versus-shared decision below therefore
applies to the identity object as well as to its Secret.

### Which action to take

| Credential path | Sharing topology | Action | Why / risk |
| --- | --- | --- | --- |
| ASO `serviceoperator.azure.com/credential-from` Secret, dedicated to the moving cluster (stock `aks-aso` or custom) | Nothing on the source references it | Label it `clusterctl.cluster.x-k8s.io/move: "true"`; the stock `aks-aso` template is already labeled | The Secret moves with the cluster and is recreated on the target. The source copy is deleted, which is safe because nothing there uses it. |
| ASO `credential-from` Secret shared with ASO resources that remain on the source | User-managed, or other inline, ASO resources on the source keep the annotation | Do not label; pre-provision an identical Secret on the target before `clusterctl move` | Labeling deletes the source copy and leaves those ASO resources without a credential. |
| `AzureClusterIdentity.spec.clientSecret`, dedicated to one cluster or identity | No other identity or cluster references the Secret | Label it | The Secret moves with the cluster and the source copy is deleted. |
| `AzureClusterIdentity.spec.clientSecret` shared by multiple clusters or identities, at least one of which stays on the source | A consumer of the shared identity remains reachable from the source | Do not label; pre-provision on the target before `clusterctl move` | Labeling removes the credential the source-resident consumer still needs. |
| Cross-namespace `AzureClusterIdentity.spec.clientSecret` | Identity in one namespace, Secret in another (`spec.clientSecret.namespace` differs from the identity's namespace) | Label the Secret only if every consumer moves (running `clusterctl move` once per namespace involved, including the Secret's); otherwise pre-provision on the target, and confirm `allowedNamespaces` on the identity | A single `clusterctl move` run discovers only its own namespace, so a labeled Secret in the other namespace is skipped, not moved. See [multitenancy](multitenancy.md#allowednamespaces). |

Every **Label** action above implies deletion of that Secret or identity from the source management cluster.
Every **Do not label** action requires you to create the object on the target before you run `clusterctl move`.

### Moving `AzureClusterIdentity.spec.clientSecret`

`AzureClusterIdentity.spec.clientSecret` is a `corev1.SecretReference`: a `name` plus a `namespace`. The
referenced Secret holds the identity's material — the `clientSecret` key for `ServicePrincipal`, and the
`certificate` and `password` keys for `ServicePrincipalCertificate`. The move semantics below are about the
referenced Secret, not about the key set, and a moved identity keeps referencing `(name, namespace)` verbatim on
the target. `clusterctl move` does not move Namespace objects themselves: for every namespace that contains
moved objects it creates an empty namespace of the same name on the target.

#### Scenario A: dedicated identity and Secret in the cluster's namespace

Use this when a single cluster and its identity are the only consumers of the Secret, and both objects live in
the namespace you run the move against. Labeling is safe: both objects move with the cluster and nothing on the
source still needs them.

```bash
# 1. Opt the identity and its Secret into the move set.
kubectl label azureclusteridentity <identity-name> -n <cluster-namespace> clusterctl.cluster.x-k8s.io/move=true
kubectl label secret <identity-secret-name> -n <cluster-namespace> clusterctl.cluster.x-k8s.io/move=true

# 2. Move the cluster. clusterctl recreates the identity, the Secret, and the cluster on the target.
clusterctl move --to-kubeconfig <target-kubeconfig> --namespace <cluster-namespace>
```

#### Scenario B: shared Secret

Do not label the Secret. Create it on the target management cluster yourself, with the same name, namespace, and
content, before you move. The source copy is left untouched, so clusters and ASO resources that stay on the
source keep their credential. Remember that you are now responsible for keeping the two copies in sync if the
credential is rotated. If the identity is dedicated to the moving cluster, label the identity (step 2); if the
identity is shared too, provision it on the target instead and leave it unlabeled.

```bash
# 1. Pre-provision the Secret on the target before moving anything.
kubectl --kubeconfig <target-kubeconfig> apply -f <identity-secret.yaml>

# 2. Label the identity only if it is dedicated to this cluster.
kubectl label azureclusteridentity <identity-name> -n <cluster-namespace> clusterctl.cluster.x-k8s.io/move=true

# 3. Then move the cluster. The moved identity resolves its reference against the
#    Secret you created in step 1.
clusterctl move --to-kubeconfig <target-kubeconfig> --namespace <cluster-namespace>
```

#### Scenario C: cross-namespace reference

Use this when the identity lives in one namespace and the Secret in another, for example an identity in namespace
`B` whose `spec.clientSecret.namespace` is `A`. Three independent things matter here:

- Who may use the identity: `allowedNamespaces` on the `AzureClusterIdentity`. An empty object allows any
  namespace, a nil field allows none, and `list` takes precedence over `selector`. See
  [multi-tenancy](multitenancy.md#allowednamespaces). This gating is unaffected by a move.
- Whether the Secret moves: a single `clusterctl move` run discovers only its own namespace, so labeling a Secret
  in namespace `A` does not help a move run against namespace `B`. The labeled object is skipped, not moved. If
  all consumers move, run the move for each namespace involved; otherwise pre-provision the Secret on the target.
- Whether the namespace exists: `clusterctl` creates an empty same-name namespace on the target for every
  namespace that contains moved objects, but it never carries over Namespace labels or objects. A namespace that
  has no moved objects must be created by you before applying a pre-provisioned Secret.

If every consumer moves, label the Secret and move once per namespace involved:

```bash
# 1. Label the Secret in the namespace that holds it.
kubectl label secret <identity-secret-name> -n <secret-namespace> clusterctl.cluster.x-k8s.io/move=true

# 2. Move each namespace involved, the Secret's namespace first, then the cluster's.
clusterctl move --to-kubeconfig <target-kubeconfig> --namespace <secret-namespace>
clusterctl move --to-kubeconfig <target-kubeconfig> --namespace <cluster-namespace>
```

If any consumer stays on the source, do not label:

```bash
# Pre-provision the namespace and the Secret on the target first.
kubectl --kubeconfig <target-kubeconfig> create namespace <secret-namespace>
kubectl --kubeconfig <target-kubeconfig> apply -f <identity-secret.yaml>

clusterctl move --to-kubeconfig <target-kubeconfig> --namespace <cluster-namespace>
```

### Verifying after the move

On the target management cluster:

- `kubectl get secret <secret-name> -n <secret-namespace>` returns the Secret with the keys the identity type
  expects, and `kubectl get azureclusteridentity <identity-name> -n <identity-namespace>` returns the moved or
  pre-provisioned identity.
- The moved `Cluster` and its CAPZ objects exist, and the ASO resources created for them reach `Ready=True`
  rather than `Ready=False` with reason `Failed` and "credential secret not found".
- The `azureserviceoperator-controller-manager` pod in `capz-system` reports no missing-credential errors.

On the source management cluster:

- Every cluster that stayed behind is still ready, and its ASO resources are still `Ready=True`.
- The `azureserviceoperator-controller-manager` pod in `capz-system` reports no credential errors for the
  resources that stayed.
- If you used the pre-provision path, the source Secret (and shared identity) is still present:
  `kubectl get secret <secret-name> -n <secret-namespace>`. If you labeled it, it is gone from the source by
  design.

**Open question:** for a Secret that several clusters or ASO resources share, the only safe action today is "do
not label, pre-provision on both sides", which duplicates the credential and cannot detect a rotation on either
side. Whether `clusterctl` move semantics should treat shared Secrets differently is a CAPI-level question that
CAPZ cannot resolve here; it would need input from `kubernetes-sigs/cluster-api`. Until that is settled, the
table above is the contract for both credential paths.

## Azure Host Identity

The identity assigned to the Azure host which in the control plane provides the identity to Azure Cloud Provider, and can be used on all nodes to provide access to Azure services during cloud-init, etc.

- User-assigned Managed Identity
- System-assigned Managed Identity
- Service Principal
- See details about each type in the [VM identity](../self-managed/vm-identity.md) page

More details in [Azure built-in roles documentation](https://learn.microsoft.com/azure/role-based-access-control/built-in-roles).
