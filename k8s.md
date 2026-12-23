# Kubernetes Gists

## version
```
kubectl version
```

## options
```
kubectl options
```

## config
```
kubectl config current-context
kubectl config get-contexts

// set cluster
kubectl config [--kubeconfig=config-demo] set-cluster <cluster-name> --server=https://<host>:<port> [--insecure-skip-tls-verify=true]
// set credentials
kubectl config [--kubeconfig=config-demo] set-credentials <credentials-name> [--client-certificate=path/to/certfile] [--client-key=path/to/keyfile] [--token=bearer_token] [--username=basic_user] [--password=basic_password]
// set context
kubectl config [--kubeconfig=config-demo] set-context <context-name> --cluster=<cluster-name> --user=<credentials-name>
kubectl config set-context --current --namespace <namespace>
// use context
kubectl config [--kubeconfig=config-demo] use-context <context-name>
// view config
kubectl config [--kubeconfig=config-demo] view --minify
```

## cluster-info
```
kubectl cluster-info
```

## api-resources
```
kubectl api-resources | grep -i <resource-name>
```

## get

```
for r in $(kubectl -n <namespace> get deployment,sts,ds | tail -n +2 | awk '{print $1}'); do echo $r; kubectl -n <namespace> get $r -o jsonpath='{.spec.template.spec.containers[0].image}'; echo; done
```

### get node
```
k get node/<node-name> -o jsonpath="{.metadata.labels['kubernetes\.io/os']}"
```

### get deployment
```
kubectl [-n <namespace>] get deployment
kubectl get deployment <deployment-name> [-o yaml|json|wide]
kubectl get deployment/<deployment-name> [-o yaml|json|wide]
kubectl get deployment/<deployment-name> -o jsonpath='{.spec.template.spec.containers[*].name}'
kubectl get deployment/<deployment-name> -o jsonpath='{.spec.template.spec.containers[0].args}'
kubectl get deployment/<deployment-name> -o jsonpath='{.spec.template.spec.containers[0].image}'
kubectl get deployment/<deployment-name> -o jsonpath='{.spec.template.metadata.annotations}'
kubectl delete deployment/<deployment-name>
```

### get pods
```
kubectl get pod
kubectl get pod <pod-name>
kubectl get pod/<pod-name>
kubectl get pod/<pod-name> -o jsonpath='{.spec.containers[*].name}'
kubectl get pod -A|--all-namespaces [--field-selector status.phase=<Pending|Running>] [-o jsonpath='{.items[*].status.conditions}']

# range .items[*].status
kubectl get pods -A --field-selector=status.phase=Pending -o jsonpath='{range .items[*].status.conditions[*]}{.status}{" "}{.reason}{"\n"}{end}'
kubectl get pods -A --field-selector=status.phase=Pending -o jsonpath='{range .items[*].status.conditions[?(@.reason=="<ContainersNotReady|ContainersNotInitialized|Unschedulable>")]}{.status}{" "}{.reason}{"\n"}{end}'

# range .items[*]
kubectl get pods -A --field-selector=status.phase=Pending -o jsonpath='{range .items[*]}{.metadata.namespace}{"/"}{.metadata.name}{" "}{.status.conditions[?(@.reason=="Unschedulable")].reason}{"\n"}{end}' | grep 'Unschedulable'

# range .items[*] + range .status.conditions
kubectl get pods -A --field-selector=status.phase=Pending -o jsonpath='{range .items[*]}{.metadata.namespace}{"/"}{.metadata.name}{" "}{"status.phase:"}{.status.phase}{" "}{range .status.conditions[*]}{"status.conditions.type:"}{.type}{" "}{"status.conditions.status:"}{.status}{" "}{"status.conditions.reason:"}{.reason}{" "}{end}{"\n"}{end}'

kubectl get pods -A --field-selector=status.phase=Pending -o jsonpath='{range .items[*]}{.metadata.namespace}{"/"}{.metadata.name}{" "}{"status.phase:"}{.status.phase}{" "}{range .status.conditions[?(@.reason=="ContainersNotReady")]}{"status.conditions.reason:"}{.reason}{" "}{end}{"\n"}{end}'
```

### get configmap
```
kubectl get configmap
kubectl get configmap/<configmap-name> [-o yaml]
```

### get secret
```
kubectl -n <namespace-name> get secret/<secret-name> -o jsonpath="{.data['tls\.key']}" | base64 -d | less
kubectl -n <namespace-name> get secret/<secret-name> -o json | jq -r '.data.password | @base64d'
```

### get events
```
kubectl get events [-n <namespace>|-A] [--sort-by='.lastTimestamp'|--watch] | less # --sort-by will be ignored if --watch is passed
```

### get crd
```
kubectl get crd <crd-name-kind>.<crd-group>|-A [-o yaml|json]
kubectl get crd/<crd-name> -o yaml | yq eval '.spec.group' -
kubectl get crd/<crd-name> -o json | jq -r '.spec.names.shortNames'
kubectl get crd/nodepools.karpenter.sh -o json | jq -r '.spec.versions[0].schema.openAPIV3Schema.properties.spec.properties.disruption.required'
kubectl get crd/nodepools.karpenter.sh -o json | jq -r '.spec.versions[0].schema.openAPIV3Schema.properties.spec.properties.disruption.default'
```

### get --raw
```
kubectl get --raw /apis/apps | jq -r .
kubectl get --raw /apis/cert-manager.io | jq -r '.versions'
kubectl get --raw /apis/external-secrets.io | jq -r '.preferredVersion'
```

## describe
```
// check for overcommitted resource limits (underprovisioned nodes)
kubectl describe node/<node-name>
```

## run
```
kubectl run <pod-name> '--image=registry.domain.tld/<image-repository>/<image-name>:<image-tag>' '--overrides={"spec": {"imagePullSecrets": [{"name": "<image-pull-secret-name>"}]}}' [-it -- <command> <arg1> ... <argn>]

kubectl run <pod-name> '--image=registry.domain.tld/<image-repository>/<image-name>:<image-tag>' '--overrides=
{
  "spec": {
    "containers": [
      {
        "name": "<container-name>",
        "image": "registry.domain.tld/<image-repository>/<image-name>:<image-tag>"
      }
    ],
    "imagePullSecrets": [
      {
        "name": "<image-pull-secret-name>"
      }
    ]
  }
}' -it -- /bin/bash -il
```

## exec
```
kubectl exec <pod> [-c <container>] -- <command> <arg1> <arg2> ... <argn>
kubectl exec <pod> [-c <container>] -- date
kubectl exec <pod> [-c <container>] -- cat /var/log/system.log
kubectl exec <pod> [-c <container>] -- nc -zv <host> <port>
kubectl exec <pod> [-c <container>] -it bash
// switch to raw terminal mode
// sends stdin to 'bash' in container <container> from pod <pod> (exec -it) and sends stdout/stderr from 'bash' back to the client (bash -il)
// --stdin = -i, --tty = -t
kubectl exec <pod> [-c <container>] -it -- /bin/bash -il
// Git Bash + winpty
winpty kubectl exec <pod> [-c <container>] -it -- bash -il
```

## debug
```
// add an ephemeral debug container to a running Pod for debugging another container in the Pod
// The --target parameter targets the process namespace of the given container.
// It is necessary for `kubectl run` as it does not enable process namespace sharing in the Pod it creates.
kubectl debug -it <pod-name> --image=busybox:1.28 --target=<container-name-to-debug>

// create a copy of a pod while adding a new container
// The `--share-processes` flag allows the containers in this Pod to see processes from the other containers in the Pod.
kubectl debug -it <pod-name-to-copy> --image=ubuntu --share-processes --copy-to=<pod-name>-debug

// create a copy of a pod while changing the container images
// The value `*=ubuntu` for the `--set-image` flag changes all container images
kubectl debug <pod-name-to-copy> --copy-to=<pod-name>-debug --set-image=*=ubuntu

// create a copy of a pod and container while changing the command
kubectl debug -it <pod-name-to-copy> --copy-to=<pod-name>-debug --container=<container-name-to-copy> -- sh
kubectl annotate --overwrite pod <pod-name>-debug livenessprobe=disabled

// kubectl debug node
kubectl debug node/<node-name> --image=<image> --profile=general -it -- chroot /host /bin/bash
// creates pod on node with 'hostPID: true'
// and the host root filesystem mounted at /host
kubectl debug node/<node-name> --image=alpine --profile=sysadmin -it -- \
  chroot /host && systemctl restart kubelet
kubectl debug node/<node-name> --image=alpine --profile=sysadmin -it -- \
  nsenter -t 1 -m -u -i -n -- crictl rmi ghcr.io/actions/actions-runner:latest

// kubectl debug node and crictl
kubectl debug node/<node-name> --image=alpine -it -- sh
CONTAINERD_ADDRESS="unix:///host/run/containerd/containerd.sock"
/host/usr/bin/crictl --runtime-endpoint=$CONTAINERD_ADDRESS images

// kubectl debug node and ctr
kubectl debug node/<node-name> --image=alpine -it -- sh
chroot /host
/usr/bin/ctr -n k8s.io images list
/usr/bin/ctr -n k8s.io images list | grep ghcr.io/actions/actions-runner:latest
/usr/bin/ctr -n=k8s.io images rm ghcr.io/actions/actions-runner:latest
/usr/bin/ctr -n=k8s.io images rm ghcr.io/actions/actions-runner@sha256:123456
/usr/bin/ctr -n k8s.io images list | grep ghcr.io/actions/actions-runner:latest
/usr/bin/ctr -n k8s.io images list | ghcr.io/actions/actions-runner@sha256:123456

// create a copy of pod with changed probes avoiding restarts
kubectl get pod/<pod-name>-debug -o json | kubectl patch --type=json -f - -p='[{"op": "replace", "path": "/spec/containers/0/livenessProbe", "value": {"exec":{"command":["/bin/sh", "-c", "cat /opt/toolchain-base/bin/liveness_probe.sh"]}}}, {"op": "replace", "path": "/spec/containers/0/readinessProbe", "value": {"exec":{"command":["/bin/sh", "-c", "cat /opt/toolchain-base/bin/readiness_probe.sh"]}}}, {"op": "replace", "path": "/metadata/name", value: "<pod-name>-debug-2"}]' --dry-run=client -o yaml | kubectl apply -f -
```

### debug container
```yaml
- name: container-name
  command: ["sh"]
```

## logs
```
kubectl logs [-f] --tail 100 [-p] <pod | type/name> [-c <container>] [-t|--timestamps]
kubectl logs [-f] --since=2h -l app=nginx --all-containers=true
```

## rollout
```
// restart daemonset
kubectl -n <namespace> rollout restart daemonset/<daemonset-name>
// watch daemonset restart
kubectl -n <namespace> rollout status daemonset/<daemonset-name>
```

## scale
```
kubectl scale --replicas=<count> deployment|rs|rc|statefulset/<name>
```

## create
```
kubectl create secret docker-registry <secretname> --docker-server=<host> \
    --docker-username=<username> --docker-password='<password>'
```

## apply
```
kubectl apply -f <file>
cat file.yml | kubectl apply -f -
kubectl apply -k|--kustomize <kustomization_dir>
```

## kustomize
```
kubectl kustomize <kustomization_dir(kustomization.yaml + all.yaml)> # view and return on STDOUT
```

### kustomization.yaml
```yaml
resources:
  - all.yaml
patchesStrategicMerge:
  - deployment.yaml
  - configmap.yaml
  - secret.yaml
```

## patch
```
kubectl -n <namespace> patch <resource-type>/<resource-name> --type='json' --patch='[{"op":"replace","path":"/<key1>/<key2>","value":<value>}]'
kubectl -n <namespace> patch <resource-type>/<resource-name> --type=json -p='[{"op":"add","path":"/<key1>/<key2>","value":<value>|{"key1":"val1"}|[<value1>,<value2>]}]'

// patch op add token-ttl=0 and enable-skip-login for kubernetes-dashboard
kubectl -n kubernetes-dashboard patch deployment/kubernetes-dashboard --type=json -p='[ \
    {"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--token-ttl=0"}, \
    {"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--enable-skip-login"} \
]'

// patch op add (replace) namespace=kubernetes-dashboard, auto-generate-certificates, authentication-mode=basic, token-ttl=0, enable-skip-login and enable-insecure-login for kubernetes-dashboard
kubectl -n kubernetes-dashboard patch deployment/kubernetes-dashboard --type='json' -p='[{"op":"add","path":"/spec/template/spec/containers/0/args","value":["--namespace=kubernetes-dashboard","--auto-generate-certificates","--authentication-mode=basic","--token-ttl=0","--enable-skip-login","--enable-insecure-login"]}]'

// patch op replace pod probe
k patch pod/<pod-name> --type=json --patch='[{"op": "replace", "path": "/spec/containers/0/livenessProbe", "value": {"exec":{"command":["/bin/sh", "-c", "cat /opt/toolchain-base/bin/liveness_probe.sh"]}}}]'

// patch merge pod probe
k patch pod/<pod-name> --type=merge -p='{"spec": {"containers": [{"name": "container-name", "livenessProbe": {"httpGet": {"path": "/healthz", "port": 8080}, "initialDelaySeconds": 10, "periodSeconds": 5}}]}}'

// patch op add service account to cluster role binding
kubectl -n kubernetes-dashboard patch clusterrolebinding/basic-user --type='json' -p='[{"op":"add","path":"/subjects/-","value":{"kind":"ServiceAccount","name":"kubernetes-dashboard","namespace":"kubernetes-dashboard"}}]'

// patch op add (replace) service accounts in cluster role binding
kubectl -n kubernetes-dashboard patch clusterrolebinding/basic-user --type=json -p='[{"op":"add","path":"/subjects","value":[{"kind":"ServiceAccount","name":"basic-user","namespace":"kubernetes-dashboard"},{"kind":"ServiceAccount","name":"kubernetes-dashboard","namespace":"kubernetes-dashboard"}]}]"

// disable pod scheduling for daemonset by adding temporary non-existing `nodeSelector`
kubectl -n <namespace> patch daemonset <ds-name> -p '{"spec": {"template": {"spec": {"nodeSelector": {"non-existing": "true"}}}}}'

// enable pod scheduling for daemonset by removing temporary non-existing `nodeSelector`
kubectl -n <namespace> patch daemonset <ds-name> --type json -p='[{"op": "remove", "path": "/spec/template/spec/nodeSelector/non-existing"}]'
```

## cp
```
// copy from pod to local system
kubectl -n <namespace> cp <pod-name>:/<container>/<path>/<file-name> ./<file-name> --retries 999

// copy from local system to container
kubectl -n <namespace> cp /local/path/<file-name> <pod-name>:/<container>/<path> -c <container-name>
```

## auth
```
## current namespace
kubectl auth can-i '*' '*'
kubectl auth can-i list deployments.extensions
kubectl auth can-i get pods [--as system:serviceaccount:<namespace>:<serviceaccount-name>]

## all namespaces
kubectl auth can-i create deployments [--as=system:serviceaccount:<namespace>:<serviceaccount-name>] --all-namespaces
kubectl auth can-i get persistentvolumeclaims [--as <user>] --all-namespaces

## specific namespace
kubectl auth can-i create pods [--as system:serviceaccount:<namespace>:<serviceaccount-name>] --namespace <namespace>
kubectl auth can-i list secrets [--as <user>] --namespace <namespace>
kubectl auth can-i create deployments [--as <user>] --namespace <namespace>
```

## customresourcedefinition
```
kubectl get customresourcedefinition
```

## explain
```
# kubectl explain customresourcedefinition|ingressclass|ingress
# kubectl explain gateways.gateway.networking.k8s.io
kubectl explain <resource-kind>[.<resource-group>]
```

## top
```
kubectl top node <node-name>
kubectl -n <namespace> top pod <pod> --containers 2>/dev/null
```

## drain
```
kubectl cordon <node-name>
// k8s >= 1.23: drain also cordons the node
kubectl drain [--ignore-daemonsets] [--delete-emptydir-data | --delete-local-data (deprecated)] [--disable-eviction] <node-name>
// power down or terminate node or delete VM backing the node if needed
// resume pod scheduling
kubectl uncordon <node-name>
```

## ReST API
```
api/v1/namespaces/<namespace-name>/status
apis/apps/v1/namespaces/<namespace-name>/deployments
```

## plugin
```
kubectl plugin list
mv kubelogin kubectl-oidc_login
// Windows
setx /M path "%path%;C:\path\to\kubectl-oidc_login.exe"
```

## crictl
crictl images | grep actions-runner
crictl rmi ghcr.io/actions/actions-runner:YOUR_TAG

## ctr and containerd
ctr -n k8s.io images list
ctr -n=k8s.io images rm ghcr.io/actions/actions-runner:latest

## docker and dockershim
docker rmi ghcr.io/actions/actions-runner:latest

## nsenter
nsenter -t 1 -m -u -i -n -- command -v crictl
nsenter -t 1 -m -u -i -n -- crictl rmi ghcr.io/actions/actions-runner:latest
nsenter -t 1 -m -u -i -n -- command -v ctr
nsenter -t 1 -m -u -i -n -- ctr -n=k8s.io images rm ghcr.io/actions/actions-runner:latest

## Deployment.v1.apps
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: <name>
  namespace: <namspace>
  labels:
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app.kubernetes.io/name: <name>
      app.kubernetes.io/instance: <instance>
  template:
    metadata:
      labels:
        app.kubernetes.io/name: <name>
        app.kubernetes.io/instance: <instance>
    spec:
      serviceAccountName: <sa-name>
      terminationGracePeriodSeconds: 120
      securityContext:
        {}
      containers:
        - name: ollama
          securityContext:
            {}
          image: "ollama/ollama:latest"
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 11434
              protocol: TCP
          env:
            - name: OLLAMA_HOST
              value: "0.0.0.0:11434"
            - name: OLLAMA_DEBUG
              value: "1"
            - name: OLLAMA_LOG_LEVEL
              value: info
          envFrom:
            - secretRef:
                name: ollama-secret
          args:
          resources:
            limits: {}
            requests:
              memory: 8192Mi
```

## Secret.v1
```
apiVersion: v1
kind: Secret
metadata:
  annotations:
  labels:
  name: ollama-secret
  namespace: <namspace>
  ownerReferences:
    - apiVersion: external-secrets.io/v1
      blockOwnerDeletion: true
      kind: ExternalSecret
      name: ollama-es
type: Opaque
immutable: false
data:
  OLLAMA_API_KEY_TEST: xyz
```

## PersistentVolume

### `PersistentVolume`s and `PersistenVolumeClaim`s

```
id
grep -E "Uid:|Gid:" /proc/1/status; ps -p 1 -o pid,user,uid,gid,cmd
cat /proc/mounts | grep <mount-path>
ls -ld "<mount-path>"
stat -c "%U %G %a %n" "<mount-path>" 2>/dev/null || true

kubectl -n <namespace> exec -it <pod-name>  -c <container-name> -- sh -c '[ -w "<mount-path>" ] && echo writable || echo not-writable'
touch <mount-path>/perm_test && ls -lah <mount-path>/perm_test && rm -v <mount-path>/perm_test
```

- PVs are cluster-scoped
- PVCs are namespaced
- StorageClasses are cluster-scoped
- EFS Access Points (APs) are EFS server resources (not namespaced).
- Pods can reference and mount PVCs referencing existing PVs (.spec.volumeName) and SCs (.spec.storageClassName) in any namespace that reference EFS APs.

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  annotations:
  finalizers:
  - kubernetes.io/pvc-protection
  labels:
  name: <pvc-name>
  namespace: <pvc-namespace>
spec:
  accessModes:
  - ReadWriteMany
  resources:
    requests:
      storage: 30Gi
  storageClassName: efs-sc
  volumeMode: Filesystem
  volumeName: <pv-name>
---
apiVersion: v1
kind: PersistentVolume
metadata:
  annotations:
  finalizers:
  - external-provisioner.volume.kubernetes.io/finalizer
  - kubernetes.io/pv-protection
  name: <pv-name>
spec:
  accessModes:
  - ReadWriteMany
  capacity:
    storage: 30Gi
  # delete claimRef
  claimRef:
    apiVersion: v1
    kind: PersistentVolumeClaim
    name: <pvc-name>
    namespace: <pvc-namspace>
  csi:
    driver: efs.csi.aws.com
    volumeAttributes:
      storage.kubernetes.io/csiProvisionerIdentity: <id>-efs.csi.aws.com
    volumeHandle: fs-<id>::fsap-<id>
  mountOptions:
  - tls
  persistentVolumeReclaimPolicy: Retain
  storageClassName: efs-sc
  volumeMode: Filesystem
```

## Finalizers

Finalizers should be defined at `.metadata.finalizers[]`. Kubernetes defines built-in finalizers at `.spec.finalizers[]`.

```
apiVersion: v1
kind: Namespace
metadata:
  name: <namespace-name>
  labels:
    name: <namespace-name>
    <group>.<org>.com: <label-value>
  annotations:
    argocd.argoproj.io/sync-options: Prune=false
  finalizers:
  - <group>.<org>.com/finalizer
spec:
  finalizers:
    - kubernetes
```

```
# get all finalizers
kubectl get all -o custom-columns=Kind:.kind,Name:.metadata.name,Finalizers:.metadata.finalizers --all-namespaces
# add finalizer
kubectl -n <namespace> patch pvc pvc-<id> --type=merge -p '{"metadata":{"finalizers":["<group>.<org>.com/finalizer"]}}'
```

## ExternalSecret.v1.external-secrets
```
ExternalSecret.v1.external-secrets -> Secret.v1
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: ollama-es
  namespace: <namespace>
spec:
  dataFrom:
  - extract:
      conversionStrategy: Default
      decodingStrategy: None
      key: path/to/ollama-secrets
      metadataPolicy: None
      version: AWSCURRENT
  refreshInterval: "24h0m0s"
  secretStoreRef:
    kind: ClusterSecretStore
    name: cluster-secretstore
  target:
    creationPolicy: Owner
    deletionPolicy: Retain
    name: ollama-secret
```

## Ingress API

`IngressClass.v1.networking.k8s.io` -> `Ingress.v1.networking.k8s.io` -> `Service`

### IngressClass.v1.networking.k8s.io
```
# k get ingressclass.v1.networking.k8s.io -A
---
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  annotations:
    meta.helm.sh/release-name: ingress-nginx
    meta.helm.sh/release-namespace: ingress-nginx
  labels:
    app.kubernetes.io/component: controller
    app.kubernetes.io/instance: ingress-nginx
    app.kubernetes.io/managed-by: Helm
    app.kubernetes.io/name: ingress-nginx
    app.kubernetes.io/part-of: ingress-nginx
    app.kubernetes.io/version: 1.14.5
    helm.sh/chart: ingress-nginx-4.14.5
  name: nginx
spec:
  controller: k8s.io/ingress-nginx
---
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  annotations:
    meta.helm.sh/release-name: traefik
    meta.helm.sh/release-namespace: traefik
  labels:
    app.kubernetes.io/managed-by: Helm
  name: nginx-traefik
spec:
  controller: traefik.io/ingress-controller
---
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  annotations:
    ingressclass.kubernetes.io/is-default-class: "false"
    meta.helm.sh/release-name: traefik
    meta.helm.sh/release-namespace: traefik
  labels:
    app.kubernetes.io/instance: traefik-custom-traefik
    app.kubernetes.io/managed-by: Helm
    app.kubernetes.io/name: traefik
    helm.sh/chart: traefik-39.0.9
  name: traefik
spec:
  controller: traefik.io/ingress-controller
```

## Gateway API

`GatewayClass` -> `Gateway` -> `Middleware` -> `TLSRoute|HTTPRoute` -> `Service`

### GatewayClass.v1.gateway.networking.k8s.io
```
# kubectl get gatewayclass.v1.gateway.networking.k8s.io [-A]
---
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: istio
spec:
  controllerName: istio.io/gateway-controller
  description: The default Istio GatewayClass
---
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  annotations:
  labels:
    app.kubernetes.io/instance: traefik-custom-traefik
    app.kubernetes.io/managed-by: Helm
    app.kubernetes.io/name: traefik
    helm.sh/chart: traefik-39.0.0
  name: traefik
spec:
  controllerName: traefik.io/gateway-controller
status:
  supportedFeatures:
  - name: BackendTLSPolicy
  - name: Gateway
  - name: GRPCRoute
  - name: HTTPRoute
  - name: HTTPRouteQueryParamMatching
  - name: HTTPRouteResponseHeaderModification
  - name: TLSRoute
```

### Gateway.v1.gateway.networking.k8s.io
```
kubectl get gateway.v1.gateway.networking.k8s.io [-A]
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: wildcard-traefik-gateway
  namespace: traefik
spec:
  gatewayClassName: traefik
  listeners:
  - name: https
    protocol: HTTPS
    port: 8443 # must match .spec.ports[*].targetPort (with .spec.ports[*].port: 443) in service and .spec.template.spec.containers[0].ports[*].containerPort in deployment of .spec.controllerName of .spec.gatewayClassName
    hostname: "*.subdomain.org.tld"
    tls:
      mode: Terminate
      certificateRefs:
      - kind: Secret
        name: traefik-tls
        namespace: traefik
    allowedRoutes:
      namespaces:
        from: All
  - name: http
    protocol: HTTP
    port: 80
    allowedRoutes:
      namespaces:
        from: All
```

### Middleware.v1alpha1.traefik.io
```
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: app-basic-auth
  namespace: app-namespace
spec:
  basicAuth:
    secret: app-basic-auth-secret
    removeHeader: false|true
```

### HTTPRoute.v1.gateway.networking.k8s.io
```
kubectl get httproute.v1.gateway.networking.k8s.io [-A]
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: app-route
  namespace: app-namespace
spec:
  parentRefs:
  - group: gateway.networking.k8s.io
    kind: Gateway
    name: wildcard-traefik-gateway
    namespace: traefik
  hostnames:
  # - "://org.com"
  # - "*.org.com"
  - "app.org.com"
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    filters:
    - type: ExtensionRef
      extensionRef:
        group: traefik.io
        kind: Middleware
        name: app-basic-auth
    backendRefs:
    - name: app-service
      port: 8080
```

## Notes

### Autoscaling

I think you mean my attempt to explain that Karpenter primarily provisiones the cluster nodes based on the sum of the resource requests for existing and new workloads. The cluster cannot scale out for already running workloads and without new resource requests.<br />

One exception to that is that if a container allocates more resources and especially more memory than available on the node and if the pod is evicted, the pod is recreated by the controlling resource such as a deployment to meet the requirements of a replicaset, the cluster is potentially scaled out, and the replacing pod is scheduled on a new node, which is usually avoided or is actually unintentional and undesirable.

### Sidecar containers
- SidecarContainers feature >= v1.29<br />
sidecar-container = init-container + container-level restart policy = `.spec.initContainers[].image/.name/.command/.volumeMounts/.readinessProbe/.livenessProbe/.startupProbe` + `.spec.initContainers[].restartPolicy: Always`

### Init containers
- Init containers = entries under `.spec.initContainers` in PodSpec
- Respect `.spec.restartPolicy: Always|OnFailure|Never`
- Init containers that exit with an error (not exit 0) are restarted if `.spec.restartPolicy: Always|OnFailure`

### Pod QoS classes

1. Guaranteed
1. Burstable
1. BestEffort

```
k get pod/<pod-name> -o=jsonpath='{.status.qosClass}'
```

For a Pod to be given a QoS class of `Guaranteed`:
- Every Container in the Pod must have a memory limit and a memory request.
- For every Container in the Pod, the memory limit must equal the memory request.
- Every Container in the Pod must have a CPU limit and a CPU request.
- For every Container in the Pod, the CPU limit must equal the CPU request.

### Pod rescheduling
```
kubectl cordon <node-name>
kubectl -n <namespace> delete pod <pod-name> [--force] [--grace-period=0]
kubectl uncordon <node-name>
```

## kube-state-metrics
```
kubectl -n <namespace> logs deployment/prometheus-kube-state-metrics | less
kubectl -n <namespace> get deployment/prometheus-kube-state-metrics -o jsonpath='{.spec.template.spec.serviceAccountName}'
kubectl auth can-i list persistentvolumeclaims --as=system:serviceaccount:<namespace>:prometheus-kube-state-metrics --all-namespaces

# get metrics
## option 1
kubectl -n <namespace> exec -it $(kubectl -n <namespace> get pod -l app.kubernetes.io/name=kube-state-metrics -o jsonpath='{.items[0].metadata.name}') -c kube-state-metrics -- curl -s http://localhost:8080/metrics
## option 2
kubectl -n <namespace> port-forward deployment/prometheus-kube-state-metrics 8080:8080
curl -s http://localhost:8080/metrics >>/tmp/ksm_metrics.txt
```

## Ingress Nginx Controller

### Default certificate in ingress-nginx-controller
```
k -n <namespace> get deployment/ingress-nginx-controller -o jsonpath='{.spec.template.spec.containers[0].args}' | grep -i "\-\-default-ssl-certificate"
```

### Certificate in Ingress resource
```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: tls-nginx-ingress
  annotations:
    kubernetes.io/ingress.class: nginx
    nginx.ingress.kubernetes.io/proxy-body-size: "100m" # custom max body size
    nginx.ingress.kubernetes.io/proxy-buffer-size: "256k"
    nginx.ingress.kubernetes.io/proxy-buffering: "on" # needed for rate limiting
    nginx.ingress.kubernetes.io/proxy-buffers-number: "8"
spec:
  ingressClassName: nginx
  tls:
  - secretName: ingress-tls-secret
    hosts:
      - https-example.foo.com
  rules:
  - host: https-example.foo.com
    http:
      paths:
      - path: /
        pathType: Prefix # ImplementationSpecific
        backend:
          service: # point to K8s Service
            name: service1
            port:
              number: 80
```

## Traefik Ingress Controller

### Traefik + Ingress.v1.networking.k8s.io + Traefik IngressClass.v1.networking.k8s.io
```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  namespace: app
spec:
  ingressClassName: traefik
  tls:
    - secretName: traefik-tls
      hosts:
        - app.<cluster-name>.<domain-name>
  rules:
    - host: app.<cluster-name>.<domain-name>
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service: # point to K8s Service
                name: foo
                port:
                  name: http
```

### Traefik + Ingress.v1.networking.k8s.io + Nginx-Traefik IngressClass.v1.networking.k8s.io

Nginx-Traefik IngressClass.v1.networking.k8s.io for support of .metadata.annotations.nginx.ingress.kubernetes.io/*
```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  namespace: app
  annotations:
    kubernetes.io/ingress.class: nginx
    nginx.ingress.kubernetes.io/proxy-body-size: "100m" # custom max body size
    nginx.ingress.kubernetes.io/proxy-buffer-size: "256k"
    nginx.ingress.kubernetes.io/proxy-buffering: "on" # needed for rate limiting
    nginx.ingress.kubernetes.io/proxy-buffers-number: "8"
spec:
  ingressClassName: nginx-traefik
  tls:
    - secretName: traefik-tls
      hosts:
        - app.<cluster-name>.<domain-name>
  rules:
    - host: app.<cluster-name>.<domain-name>
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service: # point to K8s Service
                name: foo
                port:
                  name: http
```

## Karpenter

### EC2NodeClass.karpenter.k8s.aws
```
# .spec.subnetSelectorTerms
## should match `aws eks describe-cluster --name <name> | jq -r '.cluster.resourcesVpcConfig.subnetIds'`
kubectl get ec2nodeclass <name> -o jsonpath='{.spec.subnetSelectorTerms}'
### [{"id":"subnet-1234"},{"id":"subnet-5678"}]

# .spec.securityGroupSelectorTerms
## consider `aws eks describe-cluster --name <name> | jq -r '.cluster.resourcesVpcConfig.clusterSecurityGroupId'`
## consider `aws eks describe-cluster --name <name> | jq -r '.cluster.resourcesVpcConfig.securityGroupIds'`
## security groups for worker nodes with port 10250 for k8s control plane, and 2049 for NFS and EFS
kubectl get ec2nodeclass <name> -o jsonpath='{.spec.securityGroupSelectorTerms}'
```

### NodePool

It is recommended to create NodePools that are mutually exclusive. So no `Pod` should match multiple NodePools. If multiple NodePools are matched, Karpenter will use the `NodePool` with the highest weight.

```
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  annotations:
  name: windows-nodepool
spec:
  disruption:
    budgets:
    - nodes: 25%
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 10m
  limits:
    cpu: "500"
    memory: 2000Gi
  template:
    metadata:
      labels:
        purpose: github-actions-windows
    spec:
      terminationGracePeriod: 5m
      expireAfter: Never
      taints:
        - key: dedicated
          value: github-actions-windows
          effect: NoSchedule
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: windows-nodeclass
```

```
apiVersion: v1
kind: Pod
metadata:
  annotations:
    kubectl.kubernetes.io/default-container: windows-nanoserver
    kubectl.kubernetes.io/default-logs-container: windows-nanoserver
  labels:
    run: windows-nanoserver
  name: windows-nanoserver
  namespace: admin
spec:
  containers:
  - image: mcr.microsoft.com/windows/nanoserver:ltsc2022
    imagePullPolicy: IfNotPresent
    name: windows-nanoserver
    command:
    - "ping"
    args:
    - "-t"
    - "localhost"
    resources: {}
    terminationMessagePath: /dev/termination-log
    terminationMessagePolicy: File
  dnsPolicy: ClusterFirst
  enableServiceLinks: true
  nodeSelector:
    #purpose: github-actions-windows # must match .spec.template.metadata.labels[] of NodePool
    kubernetes.io/os: windows
    kubernetes.io/arch: amd64
  preemptionPolicy: PreemptLowerPriority
  priority: 0
  restartPolicy: Always
  schedulerName: default-scheduler
  securityContext: {}
  serviceAccount: default
  serviceAccountName: default
  terminationGracePeriodSeconds: 30
  tolerations:
  - effect: NoSchedule
    key: dedicated
    operator: Equal
    value: github-actions-windows
  - effect: NoExecute
    key: node.kubernetes.io/not-ready
    operator: Exists
    tolerationSeconds: 300
  - effect: NoExecute
    key: node.kubernetes.io/unreachable
    operator: Exists
    tolerationSeconds: 300
  volumes:
  - emptyDir: {}
    name: test-volume
```

### Disruption

You can block Karpenter from voluntarily choosing to disrupt certain pods by setting the `karpenter.sh/do-not-disrupt: "true"` annotation on the pod. This is useful for pods that you want to run from start to finish without disruption. By opting pods out of this disruption, you are telling Karpenter that it should not voluntarily remove a node containing this pod.

#### Deployment
```
apiVersion: apps/v1
kind: Deployment
spec:
  template:
    metadata:
      annotations:
        karpenter.sh/do-not-disrupt: "true"
```

#### Node
```
apiVersion: v1
kind: Node
metadata:
  annotations:
    karpenter.sh/do-not-disrupt: "true"
```

#### NodePool
```
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: default
spec:
  disruption:
    budgets:
      - nodes: "0"
```

### Uninstallation

Karpenter adds a finalizer to nodes that it provisions to support graceful node termination. If Karpenter is uninstalled, these finalizers will cause the API Server to block deletion until the finalizers are removed.

```
// option 1
kubectl edit node <node-name> // remove .metadata.finalizers[].karpenter.sh/termination
// option 2
kubectl get nodes -o jsonpath='{range .items[*].metadata}{@.name}:{@.finalizers}{"\n"}' | grep "karpenter.sh/termination" | cut -d ':' -f 1 | xargs kubectl patch node --type='json' -p='[{"op": "remove", "path": "/metadata/finalizers"}]'
```

```yaml
apiVersion: v1
kind: Node
metadata:
  annotations:
    alpha.kubernetes.io/provided-node-ip: 44.113.232.235
    csi.volume.kubernetes.io/nodeid: '{"ebs.csi.aws.com":"i-0f3318a08e37ad1d0","efs.csi.aws.com":"i-0f3318a08e37ad1d0"}'
    karpenter.k8s.aws/ec2nodeclass-hash: "11711480047137636855"
    karpenter.k8s.aws/ec2nodeclass-hash-version: v4
    karpenter.sh/nodepool-hash: "11553600640820538794"
    karpenter.sh/nodepool-hash-version: v3
    node.alpha.kubernetes.io/ttl: "0"
    volumes.kubernetes.io/controller-managed-attach-detach: "true"
  finalizers:
  - karpenter.sh/termination
  labels:
    karpenter.k8s.aws/ec2nodeclass: default
    karpenter.k8s.aws/instance-category: c
    karpenter.k8s.aws/instance-cpu: "8"
    karpenter.k8s.aws/instance-cpu-manufacturer: amd
    karpenter.k8s.aws/instance-cpu-sustained-clock-speed-mhz: "3600"
    karpenter.k8s.aws/instance-ebs-bandwidth: "10000"
    karpenter.k8s.aws/instance-encryption-in-transit-supported: "true"
    karpenter.k8s.aws/instance-family: c6a
    karpenter.k8s.aws/instance-generation: "6"
    karpenter.k8s.aws/instance-hypervisor: nitro
    karpenter.k8s.aws/instance-memory: "16384"
    karpenter.k8s.aws/instance-network-bandwidth: "3125"
    karpenter.k8s.aws/instance-size: 2xlarge
    karpenter.sh/capacity-type: on-demand
    karpenter.sh/initialized: "true"
    karpenter.sh/registered: "true"
    kubernetes.io/arch: amd64
    kubernetes.io/hostname: ip-44-113-232-235.ap-southeast-1.compute.internal
    kubernetes.io/os: linux
    node.kubernetes.io/instance-type: c6a.2xlarge
    topology.ebs.csi.aws.com/zone: ap-southeast-1b
    topology.k8s.aws/zone-id: apse1-az2
    topology.kubernetes.io/region: ap-southeast-1
    topology.kubernetes.io/zone: ap-southeast-1b
  name: ip-44-113-232-235.ap-southeast-1.compute.internal
```

## Kyverno
```
# validatingwebhookconfigurations.admissionregistration.k8s.io and mutatingwebhookconfigurations.admissionregistration.k8s.io

# The Kyverno admission-controller continuously computes the webhook rules array by unioning the match blocks of every currently-active policy (of the matching type + failure-policy group), and writes that computed result into the webhook object.
# Policy.spec.rules[].match.any[].resources.kinds: [Namespace] + operations: [CREATE] -> MutatingWebhookConfiguration.webhooks[].rules[].resources: [namespaces] + operations: [CREATE]

kubectl get validatingwebhookconfigurations,mutatingwebhookconfigurations | grep kyverno
kubectl get mutatingwebhookconfigurations/kyverno-resource-mutating-webhook-cfg -o yaml

kubectl get crd -A | grep kyverno

# clusterpolicies.kyverno.io
# enforce = blocks, audit = protocol
kubectl get clusterpolicies.kyverno.io [-o custom-columns=NAME:.metadata.name,MODE:.spec.validationFailureAction,READY:.status.ready]
kubectl get clusterpolicies/<clusterpolicy-name> -o yaml

# policies.kyverno.io
kubectl get policies.kyverno.io -A

# clusterpolicyreports.wgpolicyk8s.io
kubectl get clusterpolicyreports.wgpolicyk8s.io

# policyreports.wgpolicyk8s.io
kubectl get policyreports.wgpolicyk8s.io -A
```
