# Install of ODH on Open Shift Cluster:

Note, this is the method I use to get LM-Eval installed.  It's not the only method and I'm not even sure it's the best method, but perhaps you can leverage it to quickly get an environment up and running.

0. Pre-reqs:

0.1 Need an OpenShift Cluster

0.2 Logged onto the OpenShift UI. Note, I install everything from the command line, but I need the UI to get the "Copy login command" to get the oc login token.

0.3 Need to be logged into the cluster with oc login.  Soemething like this:
```
oc login --token=sha256~XXXX --server=https://api.jim414fips.cp.fyre.ibm.com:6443
```

### 1. Install ODH with Fast Channel 
Using your terminal where you're logged in with oc login, issue this command:

```
cat << EOF | oc apply -f -
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  labels:
    operators.coreos.com/opendatahub-operator.openshift-operators: ""
  name: opendatahub-operator
  namespace: openshift-operators
spec:
  channel: fast
  installPlanApproval: Automatic
  name: opendatahub-operator
  source: community-operators
  sourceNamespace: openshift-marketplace
  startingCSV: opendatahub-operator.v2.19.0
EOF
```

You can check it started with:
```
watch oc get pods -n openshift-operators
```

### 2. Install the DSCI prerequisite Operators
2.1 Install service mesh
```
cat << EOF | oc apply -f -
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  labels:
    operators.coreos.com/servicemeshoperator.openshift-operators: ""
  name: servicemeshoperator
  namespace: openshift-operators
spec:
  channel: stable
  installPlanApproval: Automatic
  name: servicemeshoperator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
  startingCSV: servicemeshoperator.v2.6.2
EOF
```
And then check it with:
```
watch oc get pods -n openshift-operators
```

### 3. Install DSCI
```
cat << EOF | oc apply -f -
apiVersion: dscinitialization.opendatahub.io/v1
kind: DSCInitialization
metadata:
  name: default-dsci
  labels:
    app.kubernetes.io/created-by: opendatahub-operator
    app.kubernetes.io/instance: default
    app.kubernetes.io/managed-by: kustomize
    app.kubernetes.io/name: dscinitialization
    app.kubernetes.io/part-of: opendatahub-operator
spec:
  applicationsNamespace: opendatahub
  devFlags:
    logmode: production
  monitoring:
    namespace: opendatahub
    managementState: Managed
  serviceMesh:
    auth:
      audiences:
        - 'https://kubernetes.default.svc'
    controlPlane:
      metricsCollection: Istio
      name: data-science-smcp
      namespace: istio-system
    managementState: Managed
  trustedCABundle:
    customCABundle: ''
    managementState: Managed
EOF
```
And then check it: (It should go into "Ready" state after about a minute or so)
```
watch oc get dsci
```
Also note that you'll see the istio control pane start up as well here:
```
oc get pods -n openshift-operators
```
### 4. Install the DSC
```
cat << EOF | oc apply -f -
apiVersion: datasciencecluster.opendatahub.io/v1
kind: DataScienceCluster
metadata:
  name: default-dsc
spec:
  components:
    codeflare:
      managementState: Removed
    dashboard:
      managementState: Removed
    datasciencepipelines:
      managementState: Removed
    kserve:
      managementState: Removed
      serving:
        ingressGateway:
          certificate:
            type: SelfSigned
        managementState: Managed
        name: knative-serving
    kueue:
      managementState: Managed
    modelmeshserving:
      managementState: Removed
    modelregistry:
      managementState: Removed
    ray:
      managementState: Removed
    trainingoperator:
      managementState: Managed
    trustyai:
      managementState: Removed
    workbenches:
      managementState: Removed
EOF
```
Check that the pods are running:
```
watch oc get pods -n opendatahub
```
You should see these pods:
```
oc get pods -n opendatahub
NAME                                         READY   STATUS    RESTARTS   AGE
kubeflow-training-operator-dc9cf9bb5-595xx   1/1     Running   0          4h50m
kueue-controller-manager-66768ccc94-4xq4v    1/1     Running   0          4h51m
```

### 5. Configure your Kueue minimum requirements 
```
cat <<EOF | kubectl apply -f -
apiVersion: kueue.x-k8s.io/v1beta1
kind: ResourceFlavor
metadata:
  name: "cpu-flavor"
---
apiVersion: kueue.x-k8s.io/v1beta1
kind: ClusterQueue
metadata:
  name: "cq-small"
spec:
  namespaceSelector: {} # match all.
  resourceGroups:
  - coveredResources: ["cpu", "memory", "nvidia.com/gpu"]
    flavors:
    - name: "cpu-flavor"
      resources:
      - name: "cpu"
        nominalQuota: 5
      - name: "memory"
        nominalQuota: 20Gi
      - name: "nvidia.com/gpu"
        nominalQuota: 5
---
apiVersion: kueue.x-k8s.io/v1beta1
kind: LocalQueue
metadata:
  name: lq-trainer
  namespace: default
spec:
  clusterQueue: cq-small
---
apiVersion: kueue.x-k8s.io/v1beta1
kind: WorkloadPriorityClass
metadata:
  name: p1
value: 30000
description: "high priority"
---
apiVersion: kueue.x-k8s.io/v1beta1
kind: WorkloadPriorityClass
metadata:
  name: p2
value: 10000
description: "low priority"
EOF
```