Annotation: `catalog.rancher.io/ui-component: monitoring`

### Components
Header / Label Name | k8s YAML | Description | Input | Default
---|---|---|---|---|
Deploy Prometheus Operator | `prometheusOperator.enabled` | N/A | boolean | `true`
Deploy Grafana | `grafana.enabled` | N/A | boolean | `true`
Deploy Prometheus Adapter | `prometheus-adapter.enabled` | N/A | boolean | `true`

If any of these are disabled, the corresponding fields in the Basic Configuration or any fields below that are related to it should disappear from the UI and none of the values that are set on those sub-fields should be passed down to the deployment.

### Default CRs
Header / Label Name | k8s YAML | Description | Input | Default
---|---|---|---|---|
Create Default Prometheus CR | `prometheus.enabled` | N/A | boolean | `true``
Create Default PrometheusRule CRs | `defaultRules.create` | N/A | boolean | `true`
Create Default Grafana Dashboards | `grafana.defaultDashboardsEnabled` | N/A | boolean | `true

### Exporters

Header / Label Name | k8s YAML | Description | Input | Default
---|---|---|---|---|
Export Node Exporter Metrics | `nodeExporter.enabled` | N/A | `boolean` | `true`
Export Kube State Metrics | `kubeStateMetrics.enabled` | N/A | `boolean` | `true`
Export Kubelet Metrics | `kubelet.enabled` | N/A | `boolean` | `true`
Export CoreDNS Metrics | `coreDns.enabled` | N/A | `boolean` | `true`
Export KubeDNS Metrics | `kubeDns.enabled` | N/A | `boolean` | `false`

The k8 YAML for kube-controller-manager, kube-scheduler, etcd, and kube-proxy will be dependent on the value for the `Cluster Type` set in the Basic Configuration. By default, if the Cluster Type is changed, the settings here should transfer to the corresponding value in the new Cluster Type.

Header / Label Name | k8s YAML | Description | Input | Default
---|---|---|---|---|
Export Kube Scheduler Metrics | `<rke\|kubeAdm\|k3s\|kube>Scheduler.enabled` | N/A | `boolean` | `true` (disabled for Managed Cluster)
Export Kube Controller Manager Metrics | `<rke\|kubeAdm\|k3s\|kube>ControllerManager.enabled` | N/A | `boolean` | `true` (disabled for Managed Cluster)
Export Kube Proxy Metrics | `<rke\|kubeAdm\|k3s\|kube>Proxy.enabled` | N/A | `boolean` | `true`
Export Etcd Metrics | `<rke\|kubeAdm\|kube>Etcd.enabled` | N/A | `boolean` | `true` (disabled for Managed Cluster + k3s)

### Prometheus Operator

#### Resource Limits

There should be a radio button that says `Resource Limits for Prometheus Operator` (`Enabled` or `Disabled`, where the default is `Disabled`) that exposes the following fields.

Header / Label Name | k8s YAML | Description | Input | Default
---|---|---|---|---|
Memory Limit | `prometheusOperator.resources.limits.memory` | Maximum amount of memory that the Prometheus Operator pod is allowed to use on a node | `string` | `500Mi`
CPU Limit | `prometheusOperator.resources.limits.cpu` | Maximum amount of CPU that the Prometheus Operator pod is allowed to use on a node | `string` | `200m`
Request For Memory | `prometheusOperator.resources.requests.memory` | Minimum amount of memory that should be allocated to a Prometheus Operator pod from a node | `string` | `100Mi`
Request For CPU | `prometheusOperator.resources.requests.cpu` | Minimum amount of CPU that should be allocated to a Prometheus Operator pod from a node | `string` | `100m`

### Prometheus

### Grafana

#### Resource Limits

There should be a radio button that says `Resource Limits for Grafana` (`Enabled` or `Disabled`, where the default is `Disabled`) that exposes the following fields.

Header / Label Name | k8s YAML | Description | Input | Default
---|---|---|---|---|
Memory Limit | `grafana.resources.limits.memory` | Maximum amount of memory that the Grafana pod is allowed to use on a node | `string` | `200Mi`
CPU Limit | `grafana.resources.limits.cpu` | Maximum amount of CPU that the Grafana pod is allowed to use on a node | `string` | `200m`
Request For Memory | `grafana.resources.requests.memory` | Minimum amount of memory that should be allocated to a Grafana pod from a node | `string` | `100Mi`
Request For CPU | `grafana.resources.requests.cpu` | Minimum amount of CPU that should be allocated to a Grafana pod from a node | `string` | `100m`

###