# helm

Default configuration files location: `~/.config/helm`<br />
Custom config files location: `export HELM_CONFIG_HOME=<directory>`

## version
```
helm version
```

## create
```
helm create <chart-name>
```

### Chart .gitignore

```markdown
# .gitignore Helm chart

## Files
*.zip
*.tar.gz
*.tar
*.tgz
*.bak
*.swp
*.swo
*.DS_Store
*.local

### Helm files
### prevent inclusion of files created and dependencies downloaded via 'helm dependency update'
*.tgz
Chart.lock

## IDE
.idea/
.vscode/

## Eclipse
.project
```

## exection flow
```
lint -> template -> repo add -> repo update -> registry login -> dependency update -> package -> push -> pull -> install/upgrade -> registry logout
```

## lint
```
helm lint
```

## template
```
helm template <release-name> [[<repo-name>/]<chart-name> | .] -n <namespace> --create-namespace [-f values.yaml -f values2.yaml] [--post-renderer ./path/to/executable|hook.sh(kubectl kustomize <kustomization_dir>) \] --dry-run=server --debug [--kube-version v1.25.0]
```

## repo

### repo index
```
helm repo index <sub-folder-for-index-file/> --url <url-path-for-helm-chart-package>
```

### repo add

Default config file: `~/.config/helm/repositories.yaml`

```
helm repo add <repo-name> <repo-url | https://charts.external-secrets.io>
helm repo update  // force refresh chart version
helm repo list
```

## registry

Helm repos in OCI-based registries
Default config file: `~/.config/helm/registry/config.json`, similar to `~/.docker/config.json`

```yaml
apiVersion: v2
name: helm-chart
description: A Helm chart for Kubernetes
type: application
version: 0.0.1
appVersion: "0.0.1"
# Library dependencies
dependencies:
- name: helm-library
  version: 1.0.0-SNAPSHOT
  repository: "oci://container.registry.io/helm"
```

```
# export HELM_EXPERIMENTAL_OCI=1 (version < 3.8.0)
export HELM_REGISTRY_CONFIG="~/.config/helm/registry/config.json"
helm registry login container.registry.io --username|-u <user-name> -p <password>|--password-stdin
helm registry logout container.registry.io
```

## dependency
```
# generate Chart.lock, create /charts directory and download dependencies
helm dependency update
# reconstruct chart dependencies and build out charts/ directory from Chart.lock file
# If no Chart.lock file is found, 'helm dependency build' will mirror/call 'helm dependency update'
helm dependency build
```

## package
```
# download and extract dependencies in /charts directory
helm package <chart-name>|<directory>|. [--destination packaged] [--dependency-update]
```

## push
```
# upload a chart to a repo in an OCI-based registry
helm push chart-0.1.0.tgz oci://localhost:5000/helm-charts
```

## pull

```
// helm pull [chart URL | repo/chartname] [...] [flags]

// with chartname
helm pull <repo-name>/<chart-name> --version <version | 0.7.0> [--untar] [--untardir . | ./<optional-subdir>]

// with repo URL
helm pull <chart-name> --repo <repo-url | https://charts.external-secrets.io> --version <version | 0.9.11> [--untar] [--untardir . | ./<optional-subdir>]

// with repo in an OCI-based registry
helm pull oci://localhost:5000/helm-charts/chart --version <version | 0.1.0>
```

## install
```
helm install <release-name> [<repo-name>/]<chart-name> | . (=local chart with subchart dependencies) \
  --name=<application-name> \
  -n <namespace> | --namespace <namespace> \
  --create-namespace \
  -f | --values [<dir>/]values.yaml \
  [--set clusterName=<cluster-name> \]
  [--set ingress.enabled=true \]
  [--set "ingress.hosts[0].host=<app.domain.tld>,ingress.hosts[0].paths[0].path=/" \]
  [--set image.pullPolicy=Always \]
  [--set installCRDs=true \]
  [--post-renderer ./path/to/executable|hook.sh(kubectl kustomize <kustomization_dir>) \]
  [--version <chart-version>]
  [--take-ownership]
  --timeout=10m \
  --debug \
  [--wait --dry-run[=<server|client>] | --atomic]
```

## upgrade
```
helm upgrade -i <release-name> [<repo-name>/]<chart-name> | . (=local chart with subchart dependencies) \
  -n <namespace> | --namespace <namespace> \
  --create-namespace \
  -f | --values [<dir>/]values.yaml \
  [--set ingress.enabled=true \]
  [--set "ingress.hosts[0].host=<app.domain.tld>,ingress.hosts[0].paths[0].path=/" \]
  [--post-renderer ./path/to/executable|hook.sh(kubectl kustomize <kustomization_dir>) \]
  [--version <chart-version>]
  [--take-ownership]
  --timeout=10m \
  --debug \
  [--wait --dry-run[=<server|client>] | --atomic]
```

## list

```
helm list -a
helm list -aq
```

## get

```
helm [-n <namespace>] get all <release-name>
helm [-n <namespace>] get manifest <release-name>
helm [-n <namespace>] get values <release-name> [--revision <revision>]
```

## uninstall

```
helm uninstall <name> -n <namespace> # formerly helm delete <name>
```

## history
```
helm -n <namespace> history <release>
helm -n <namespace> get values <release> [--revision <revision>] [| grep -A 5 image]
```

## rollback
```
helm [-n <namespace>] rollback <release> <revision>
```

## root context
```
# save root context in variable $root
{{- $root := . -}}

# pass root context $ into include function
{{- define "function" -}}
{{- $ := index . 0 }}
{{- $arg := index . 1 }}
{{- range $path, $_ := $.Files.Glob $arg }}
{{- end }}

{{- include "function" (list $ "common/**.json") }}
```

## if
```
{{/*
Helm uses the Go template language, and each condition within an if statement is evaluated independently, which means that the second condition will be evaluated regardless of the first.
In Helm, when using conditions in templates, even if the first condition is false, the second condition is still parsed and evaluated.
*/}}
{{- if and .Values.auth.proxy .Values.auth.proxy.url }}{{/* not working */}}
{{- if and .Values.auth.proxy (default false .Values.auth.proxy.url) }}{{/* not working */}}
{{- if (.Values.auth.proxy).url }}{{/* working */}}
"proxy-url": "{{ .Values.auth.proxy.url }}",
{{- else if and (.Values.auth.proxy).enabled (.Values.general.proxy).proxyURL (.Values.general.proxy).proxyPort }}
"proxy-url": "http://{{ .Values.general.proxy.proxyURL }}:{{ .Values.general.proxy.proxyPort }}",
{{- end }}
```

## index
```
### index for map keys with "-"
{{- $apps := index .Values "argocd-apps" "applications" -}}

### index and splitList
{{- $serviceHostname := "" -}}
{{- $gatewayName := "" -}}

{{- $services := index .Values "sub-chart" "service" -}}
{{- range $service := $services -}}
  {{- if eq $service.name "mongodb" -}}
    {{- $serviceHostname = default "" (first $service.hosts) -}}
    {{- $gatewayFullname := default "" (first $service.overrideGateway) -}}
    {{- if $gatewayFullname -}}
      {{- $gatewayNameParts := splitList "/" $gatewayFullname -}}
      {{- if eq (len $gatewayNameParts) 2 -}}
        {{- $gatewayName = index $gatewayNameParts 1 -}}
      {{- end -}}
    {{- end -}}
  {{- end -}}
{{- end -}}
```

## dig
```
{{- $apps := dig "argocd-apps" "applications" list .Values -}}
```

## Named Templates (Functions)
```
# _helpers.tpl
{{/*
Extract the last segment of a secret path and sanitize it as a Kubernetes-compliant name.
Example: "app/backend/My_Secret" -> "my-secret"
*/}}
{{- define "path.basename" -}}
{{- . | base | lower | replace "_" "-" | replace "." "-" | replace ":" "-" | replace "/" "-" | replace " " "-" | trunc 63 | trimSuffix "-" }}
{{- end }}

{{- define "backend.configSecretName" -}}
{{- if .Values.backend.configSecretName }}
{{- .Values.backend.configSecretName }}
{{- else }}
{{- include "path.basename" .Values.backend.configSecretPath }}
{{- end }}
{{- end }}

# deployment.yaml
- name: BEARER_TOKEN
  valueFrom:
    secretKeyRef:
      name: {{ include "backend.configSecretName" . }}
      key: bearer_token
```

## Post Rendering

### hook.sh
```
#!/bin/bash
# hook.sh
cat <&0 > <kustomization_dir>/all.yaml
kubectl kustomize <kustomization_dir>
```

## Release Storage Backends
```
export HELM_DRIVER=<secret|configmap|sql> # Helm v3 default = secret
export HELM_DRIVER_SQL_CONNECTION_STRING=postgresql://helm-postgres:5432/helm?user=helm&password=changeme
kubectl get secret --all-namespaces -l "owner=helm"
```

## Chart

### Chart adaptation
```
# ordered from least to most adaptability
1. hosted remote chart
2. parent (wrapper) chart with subchart (helm dependency update)
3. copied chart (helm pull)
```

### Chart structure
```
main-chart-name/
├── Chart.yaml
├── values.yaml
├── templates/
│   ├── external-secrets.yaml
│   ├── ingress.yaml
│   └── httproute.yaml
└── charts/
    └── subchart-name-1/ # pulled and extracted subchart
        ├── Chart.yaml
        ├── values.yaml
        └── templates/   # customized subchart templates
            ├── deployment.yaml
            ├── secrets.yaml
            └── service.yaml
```

### Wrapper chart values.yaml
```
# main-chart-name/values.yaml

replicaCount: 1

# subchart values (must match subchart directory name)
mariadb:
  auth:
    database: db-name
```

## Annotations

### helm.sh/resource-policy: keep

The annotation `helm.sh/resource-policy: keep` in `.metadata.annotations` instructs Helm to skip the deletion of a resource when `helm uninstall`, `helm upgrade` or `helm rollback` would result in its deletion. However, a resource with the annotation `helm.sh/resource-policy: keep` in `.metadata.annotations` becomes unmanaged with `helm uninstall`, or orphaned with `helm upgrade` or `helm rollback` if the resource is not part of a new release. A resource is unmanaged or orphaned if the annotations `meta.helm.sh/release-name` and `meta.helm.sh/release-namespace` and the label `app.kubernetes.io/managed-by` are not set.

```yaml
apiVersion: v1
kind: Secret
metadata:
  annotations:
    helm.sh/resource-policy: keep
    meta.helm.sh/release-name: <app>-bootstrap
    meta.helm.sh/release-namespace: argocd
  labels:
    app.kubernetes.io/managed-by: Helm
```

## Release resource migration and adoption
```
# option 1
kubectl annotate <type>/<name> meta.helm.sh/release-name="<release-name>" --overwrite
kubectl annotate <type>/<name> meta.helm.sh/release-namespace="<release-namespace>" --overwrite
kubectl label <type>/<name> app.kubernetes.io/managed-by=Helm --overwrite
# option 2
helm upgrade -i <release-name> [<repo-name>/]<chart-name> | . --take-ownership
```
