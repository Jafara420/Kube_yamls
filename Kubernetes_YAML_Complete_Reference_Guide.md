# Kubernetes YAML Complete Reference Guide

A structured and practical reference for Kubernetes YAML configuration.

This guide explains:

-   Full YAML structure
-   Where fields belong
-   Where fields are invalid
-   Pod vs Deployment hierarchy
-   Scheduling (nodeName, nodeSelector, affinity)
-   Taints and tolerations
-   Volumes
-   Controllers
-   Services
-   Advanced fields
-   Common mistakes

------------------------------------------------------------------------

# 1. Kubernetes YAML Structure

Every Kubernetes manifest follows this structure:

``` yaml
apiVersion: <group/version>
kind: <ResourceKind>
metadata:
  name: <name>
  namespace: <namespace>
spec:
  ...
```

## Root-Level Fields

  Field        Required   Description
  ------------ ---------- ---------------------------------------
  apiVersion   Yes        API group/version
  kind         Yes        Resource type
  metadata     Yes        Object identity
  spec         Usually    Desired state
  status       No         System managed (never write manually)

------------------------------------------------------------------------

# 2. Metadata

``` yaml
metadata:
  name: my-app
  namespace: default
  labels:
    app: nginx
  annotations:
    description: "Production frontend"
```

Valid fields:

-   name
-   namespace
-   labels
-   annotations
-   ownerReferences
-   finalizers

❌ Invalid inside metadata: - spec - containers - replicas - nodeName

------------------------------------------------------------------------

# 3. Pod

Minimal example:

``` yaml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
  - name: nginx
    image: nginx
```

------------------------------------------------------------------------

## 3.1 Pod.spec Fields

### Required

-   containers

### Common Pod-Level Fields

  Field                Purpose
  -------------------- -------------------------
  containers           Required container list
  volumes              Shared storage
  tolerations          Taint matching
  affinity             Advanced scheduling
  nodeSelector         Simple scheduling
  nodeName             Force specific node
  restartPolicy        Restart behavior
  serviceAccountName   Identity
  imagePullSecrets     Private registry
  securityContext      Pod security
  hostNetwork          Use node network

------------------------------------------------------------------------

## 3.2 Container Fields

``` yaml
containers:
- name: app
  image: nginx:1.25
  ports:
  - containerPort: 80
```

Valid container-level fields:

-   name
-   image
-   command
-   args
-   env
-   ports
-   resources
-   volumeMounts
-   livenessProbe
-   readinessProbe
-   startupProbe
-   securityContext
-   imagePullPolicy

❌ Invalid inside container: - nodeName - tolerations - volumes -
restartPolicy

------------------------------------------------------------------------

# 4. Scheduling

## 4.1 nodeName (Hard Assignment)

``` yaml
spec:
  nodeName: worker-1
```

Bypasses scheduler.

------------------------------------------------------------------------

## 4.2 nodeSelector

``` yaml
spec:
  nodeSelector:
    disktype: ssd
```

Node must have matching label.

------------------------------------------------------------------------

## 4.3 Affinity (Advanced Scheduling)

``` yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: disktype
            operator: In
            values:
            - ssd
```

Types:

-   requiredDuringSchedulingIgnoredDuringExecution (hard rule)
-   preferredDuringSchedulingIgnoredDuringExecution (soft rule)

------------------------------------------------------------------------

# 5. Taints and Tolerations

## Taint (Applied to Node)

``` bash
kubectl taint nodes worker-1 key=value:NoSchedule
```

Types: - NoSchedule - PreferNoSchedule - NoExecute

------------------------------------------------------------------------

## Toleration (Applied to Pod)

``` yaml
spec:
  tolerations:
  - key: "key"
    operator: "Equal"
    value: "value"
    effect: "NoSchedule"
```

Must match node taint.

------------------------------------------------------------------------

# 6. Volumes

## Pod-Level

``` yaml
spec:
  volumes:
  - name: myvol
    emptyDir: {}
```

## Container-Level

``` yaml
volumeMounts:
- name: myvol
  mountPath: /data
```

Volume types:

-   emptyDir
-   hostPath
-   configMap
-   secret
-   persistentVolumeClaim

------------------------------------------------------------------------

# 7. Deployment

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mydeploy
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx
```

------------------------------------------------------------------------

## Deployment.spec Fields

  Field      Required
  ---------- ----------
  replicas   No
  selector   Yes
  template   Yes
  strategy   Optional

------------------------------------------------------------------------

## Strategy

``` yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 1
```

Types: - RollingUpdate - Recreate

------------------------------------------------------------------------

# 8. DaemonSet

Runs one Pod per node.

No replicas field allowed.

------------------------------------------------------------------------

# 9. StatefulSet

Used for: - Stable identity - Ordered rollout - Persistent storage

``` yaml
spec:
  serviceName: "nginx"
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 1Gi
```

------------------------------------------------------------------------

# 10. Service

``` yaml
apiVersion: v1
kind: Service
spec:
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
  type: ClusterIP
```

Types: - ClusterIP - NodePort - LoadBalancer - ExternalName

------------------------------------------------------------------------

# 11. ConfigMap

``` yaml
apiVersion: v1
kind: ConfigMap
data:
  key: value
```

------------------------------------------------------------------------

# 12. Secret

``` yaml
apiVersion: v1
kind: Secret
type: Opaque
data:
  password: base64value
```

------------------------------------------------------------------------

# 13. Namespace

``` yaml
apiVersion: v1
kind: Namespace
```

------------------------------------------------------------------------

# 14. Master Hierarchy

    Deployment
     └── spec
          └── template
                └── spec
                      ├── containers
                      ├── tolerations
                      ├── volumes
                      ├── affinity
                      └── nodeSelector

If it affects scheduling/runtime → template.spec\
If it affects replica management → Deployment.spec

------------------------------------------------------------------------

# 15. Pro Tip

Use:

``` bash
kubectl explain pod.spec
kubectl explain deployment.spec.template.spec
```

To see exactly where fields are valid.

------------------------------------------------------------------------

This document is designed as a practical YAML placement reference for
real-world Kubernetes usage and CKA-level understanding.
