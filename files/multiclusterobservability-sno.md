# Red Hat Advanced Cluster Management (RHACM) MultiCluster Observability Setup Guide for Single Node OpenShift (SNO)

This document provides a single, complete, end-to-end guide to deploy RHACM MultiCluster Observability on a Single Node OpenShift (SNO) hub cluster (`SNO1`) importing a managed cluster (`SNO2`), using Ceph RGW S3-compatible object storage.

---

## Prerequisites

- **RHACM Operator** installed and active on the hub cluster (`SNO1`).
- **Managed Cluster** (`SNO2`) imported and reporting `Ready` in RHACM.
- **Ceph RGW Bucket** created (e.g., `observability`) and network-accessible from `SNO1`.
- **OpenShift CLI (`oc`)** logged in with `cluster-admin` privileges on `SNO1`.

---

## Step 1: Create the Observability Namespace

Create the dedicated namespace on the hub cluster (`SNO1`):

```bash
oc create namespace open-cluster-management-observability
```

**Verification:**
```bash
oc get ns open-cluster-management-observability
```
*Expected Status:* `Active`

---

## Step 2: Create the Object Storage Secret (`thanos-object-storage`)

Create a local configuration file named `thanos.yaml` containing your Ceph RGW credentials and endpoint details.

> **Note on HTTPS/TLS:** If Ceph RGW uses HTTPS with an internal or self-signed TLS certificate, set `insecure: false` and add `insecure_skip_verify: true` under `http_config`.

```yaml
type: s3
config:
  bucket: "observability"
  endpoint: "cephadmin.local.labmesh.org:9443"
  insecure: false
  http_config:
    insecure_skip_verify: true
  access_key: "<YOUR_ACCESS_KEY>"
  secret_key: "<YOUR_SECRET_KEY>"
```

Create the Kubernetes secret from `thanos.yaml`:

```bash
oc create secret generic thanos-object-storage \
  -n open-cluster-management-observability \
  --from-file=thanos.yaml=thanos.yaml
```

**Verification:**
```bash
oc get secret thanos-object-storage -n open-cluster-management-observability
```
*Expected Output:* Secret exists and displays `thanos.yaml` under the `DATA` column.

---

## Step 3: Deploy the SNO-Optimized MultiClusterObservability CR

Default RHACM Observability deploys multi-replica high-availability components. For Single Node OpenShift (SNO), use the `spec.advanced` section to scale all components down to single-pod instances (`replicas: 1`).

Create a manifest named `mco.yaml`:

```yaml
apiVersion: observability.open-cluster-management.io/v1beta2
kind: MultiClusterObservability
metadata:
  name: observability
spec:
  observabilityAddonSpec: {}
  storageConfig:
    metricObjectStorage:
      name: thanos-object-storage
      key: thanos.yaml
  advanced:
    store:
      replicas: 1
    receive:
      replicas: 1
    alertmanager:
      replicas: 1
    storeMemcached:
      replicas: 1
    queryFrontendMemcached:
      replicas: 1
    rbacQueryProxy:
      replicas: 1
    grafana:
      replicas: 1
```

Apply the manifest:

```bash
oc apply -f mco.yaml
```

**Verification:**
```bash
oc get mco observability -o jsonpath='{.status.conditions}' | jq .
```
*Expected Output:* `Type: Ready`, `Status: "True"`, `Reason: Ready`

---

## Step 4: Verify Observability Pods on Hub (`SNO1`)

Check the status of all pods in the observability namespace:

```bash
oc get pods -n open-cluster-management-observability
```

**Verification Checklist:**
- All pods report `Running` status.
- `observability-thanos-store-shard-0-0` displays `1/1` in the `READY` column.
- Verify object storage synchronization by inspecting the store logs:
  ```bash
  oc logs -n open-cluster-management-observability observability-thanos-store-shard-0-0 -c thanos-store --tail=20
  ```
  Look for `bucket store ready` and `changing probe status status=ready`.

---

## Step 5: Verify Metrics Collector on Managed Cluster (`SNO2`)

Once MCO is active on the hub, RHACM automatically deploys the metrics collection agent to `SNO2`.

Switch context to `SNO2` and run:

```bash
oc get pods -n open-cluster-management-observability-addon
```

**Verification:**
Confirm `endpoint-metrics-operator` and `metrics-collector` pods are `1/1` and `Running`.

---

## Step 6: Access Grafana & View Dashboards

Retrieve the Grafana route URL on `SNO1`:

```bash
oc get route grafana -n open-cluster-management-observability -o jsonpath='https://{.spec.host}{"\n"}'
```

**Verification & Dashboard Navigation:**
1. Open the URL in a browser and authenticate using your OpenShift cluster-admin credentials via OAuth.
2. Navigate to **Dashboards** to view cluster metrics.
3. Search for **KubeVirt** / **Virtualization** to access OpenShift Virtualization / KubeVirt dashboards for managed clusters.
