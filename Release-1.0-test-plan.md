# Test dimensions：

|     Stacks     | Description | Operator Installation Packages  | Kubernetes Cluster |  1.18    | 1.19  | 1.20 |
|----------------|-------------|------------------------|--------------------|----------|-------|------|
| Minimal stack  | Only Harbor core components + PVs + external psql and redis | [Helm Chart](https://github.com/goharbor/harbor-operator/blob/master/docs/installation/by-helm-chart.md)   | [Kind](https://github.com/goharbor/harbor-operator/blob/master/docs/installation/kind-installation.md)| :heavy_check_mark:  |     |   |
| Standard stack [1] | Harbor core+optional components + PVs + external psql and redis | [Helm Chart](https://github.com/goharbor/harbor-operator/blob/master/docs/installation/by-helm-chart.md)     | TMC/TKG cluster |    |     | :heavy_check_mark: |
| Standard stack [2] | Harbor core+optional components + PVs + external psql and redis | [Kustomization](https://github.com/goharbor/harbor-operator/blob/master/docs/installation/kustomization-custom.md)     | [Kind](https://github.com/goharbor/harbor-operator/blob/master/docs/installation/kind-installation.md) | | :heavy_check_mark:  |   |
| Mixed stack    | Harbor core+optional components + PVs + incluster services (psql and redis) | [Kustomization](https://github.com/goharbor/harbor-operator/blob/master/docs/installation/kustomization-custom.md) | TMC/TKG cluster | :heavy_check_mark:  |     |   |
| Full stack [1] | Harbor core components + incluster services (minio,psql and redis) | [Kustomization](https://github.com/goharbor/harbor-operator/blob/master/docs/installation/kustomization-all-in-one.md) | [Kind](https://github.com/goharbor/harbor-operator/blob/master/docs/installation/kind-installation.md) |   | :heavy_check_mark:  |   |
| Full stack [2] | Harbor core+optional components + incluster services (minio,psql and redis) | [Kustomization](https://github.com/goharbor/harbor-operator/blob/master/docs/installation/kustomization-all-in-one.md) | TMC/TKG cluster |   |     | :heavy_check_mark: 
 |

## Refereneces

For more guidelines, check the [README](https://github.com/goharbor/harbor-operator/blob/master/README.md) document.