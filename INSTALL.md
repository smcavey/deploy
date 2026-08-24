# ACM Dev DOWNSTREAM Install

## 1. CatalogSources

Update digests as needed.

```bash
oc apply -f - <<'EOF'
apiVersion: operators.coreos.com/v1alpha1
kind: CatalogSource
metadata:
  name: acm-dev-catalog
  namespace: openshift-marketplace
spec:
  displayName: 'acm-dev-catalog:latest-5.0'
  image: 'quay.io:443/acm-d/acm-dev-catalog:5.0.0-DOWNSTREAM-2026-07-31-15-23-59'
  publisher: grpc
  sourceType: grpc
  updateStrategy:
    registryPoll:
      interval: 10m
---
apiVersion: operators.coreos.com/v1alpha1
kind: CatalogSource
metadata:
  name: mce-dev-catalog
  namespace: openshift-marketplace
spec:
  displayName: 'mce-dev-catalog:latest-5.0'
  image: 'quay.io:443/acm-d/mce-dev-catalog:5.0.0-DOWNSTREAM-2026-07-31-15-17-51'
  publisher: grpc
  sourceType: grpc
  updateStrategy:
    registryPoll:
      interval: 10m
EOF
```

## 2. OperatorGroup + Subscription

```bash
oc create namespace open-cluster-management
oc apply -n open-cluster-management -f - <<'EOF'
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: default
spec:
  targetNamespaces:
  - open-cluster-management
---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: acm-operator-subscription
spec:
  installPlanApproval: Automatic
  name: advanced-cluster-management
  source: acm-dev-catalog
  sourceNamespace: openshift-marketplace
EOF
```

Wait: `oc get csv -n open-cluster-management -w`

## 3. MultiClusterHub

```bash
oc apply -n open-cluster-management -f - <<'EOF'
apiVersion: operator.open-cluster-management.io/v1
kind: MultiClusterHub
metadata:
  name: multiclusterhub
  annotations:
    installer.open-cluster-management.io/mce-subscription-spec: '{"source": "mce-dev-catalog"}'
spec: {}
EOF
```

Wait: `oc get mch -n open-cluster-management -w`

## 3.5. Pull Secret

```bash
DOCKER_CONFIG_JSON=`oc extract secret/pull-secret -n openshift-config --to=-`
```

```bash
oc create secret generic multiclusterhub-operator-pull-secret \
    -n open-cluster-management \
    --from-literal=.dockerconfigjson="$DOCKER_CONFIG_JSON" \
    --type=kubernetes.io/dockerconfigjson
```

https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.8/html-single/observability/index#enabling-observability

**Note:** The `mce-subscription-spec` annotation source must match the MCE CatalogSource name from step 1.

## 4. MCE OperatorGroup + Subscription

```bash
oc create namespace multicluster-engine
oc apply -n multicluster-engine -f - <<'EOF'
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: default
spec:
  targetNamespaces:
  - multicluster-engine
---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: multicluster-engine
spec:
  channel: stable-5.0
  installPlanApproval: Automatic
  name: multicluster-engine
  source: mce-dev-catalog
  sourceNamespace: openshift-marketplace
EOF
```

Wait: `oc get csv -n multicluster-engine -w`

## 5. MultiClusterEngine

```bash
oc apply -f - <<'EOF'
apiVersion: multicluster.openshift.io/v1
kind: MultiClusterEngine
metadata:
  name: multiclusterengine-sample
spec: {}
EOF
```

Wait: `oc get multiclusterengine -w`
