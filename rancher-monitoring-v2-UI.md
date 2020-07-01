## UI Elements

### Custom UI: Grafana Dashboard

A ConfigMap or Secret with a particular label `grafana_dashboard` that persists a Grafana dashboard.

Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Type | `kind` | Radio button for `ConfigMap` or `Secret` | `ConfigMap`
Labels | `metadata.labels` | Ability to supply `key` `value` pairs | `grafana_dashboard` `1`
Dashboards | `data.<name>` (per dashboard) | `name`: String<br>`dashboard.json`: JSON | Empty

Should be able to add multiple Dashboard entries in a single Grafana Dashboard by clicking on a "+" button.

### Custom UI: Grafana Datasource

A ConfigMap or Secret with a particular label `grafana_datasource` that adds a Grafana datasource.

Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Type | `kind` | Radio button for `ConfigMap` or `Secret` | `Secret`
Labels | `metadata.labels` | Ability to supply `key` `value` pairs | `grafana_datasource` `1`
Datasources | `data.<name>` (per datasource) | `name`: String<br>`datasource.yaml`: YAML | Empty

Should be able to add multiple Datasource entries in a single Grafana Datasource by clicking on a "+" button.

On create/edit, user should be notified via banner that they need to restart their Grafana deployment to see changes (based on the [Grafana docs](https://github.com/helm/charts/tree/master/stable/grafana#sidecar-for-datasources)).

### UI Elements

#### LabelSelector
Header / Label Name | k8s YAML | Input
---|---|---|
matchLabels | `*.matchLabels` | Pairs of String inputs for labels' `key` and `value`
matchExpressions | `*.matchExpressions` | `key`: String<br>`operator`: Dropdown (`In`, `NotIn`, `Exists` and `DoesNotExist`)<br>`values`: List of Strings. Only required to have at least one element if `operator` is `In` or `NotIn`, otherwise disabled.

When nil, the LabelSelector should be collapsed into a button with `Edit` labeled on it; if submitted without any values, it should submit an empty JSON dictionary {}.

#### Secret
Header / Label Name | k8s YAML | Input
---|---|---|
name | `*.name` | Dropdown of all secrets in resource's namespace; value should be string with Secret's `metadata.name`
key | `*.key` | String representing a particular key in the secret (can this be a dropdown?)


### CRD: Prometheus

Configures a Prometheus server deployment based on selected ServiceMonitors, PodMonitors, and PrometheusRules

#### Main Section

_Namespace Selectors Help Text: Allows you to select resources from namespaces outside of `cattle-monitoring` based on labels attached to the Namespaces. By default, the Prometheus deployment namespace is selected._

_Label Selectors Help Text: Allows you to filter resources within the selected namespaces by labels attached to the resource. By default, all resources are selected in the selected namespaces._

#### ServiceMonitor
Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Namespace Selector | `spec.serviceMonitorNamespaceSelector` | See `LabelSelector` | nil
Labels Selector | `spec.serviceMonitorSelector` | See `LabelSelector` | nil

If possible, we should provide links to all ServiceMonitors which match the Labels Selector within all Namespaces that match the Namespace Selector here.

#### PodMonitors
Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Namespace Selector | `spec.podMonitorNamespaceSelector` | See `LabelSelector` | nil
Labels Selector | `spec.podMonitorSelector` | See `LabelSelector` | nil

If possible, we should provide links to all PodMonitors which match the Labels Selector within all Namespaces that match the Namespace Selector here.

#### PrometheusRules
Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Namespace Selector | `spec.rulesNamespaceSelector` | See `LabelSelector` | nil
Labels Selector | `spec.rulesSelector` | See `LabelSelector` | nil

If possible, we should provide links to all PrometheusRules which match the Labels Selector within all Namespaces that match the Namespace Selector here.

#### AlertManagers
Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Namespace | `spec.alerting.alertmanagers[i].namespace` | Dropdown list of namespaces with ability to supply free-form text | `cattle-monitoring`
Name | `spec.alerting.alertmanagers[i].name` | Dropdown list of names of AlertManagers within the selected namespace with ability to supply free-form text; should be disabled if namespace is not selected yet | `cattle-monitoring`
Port | `spec.alerting.alertmanagers[i].port` | Integer | 9093
Advanced Configuration | `.spec.alerting.alertmanagers[I].*` | YAML | empty

For Advanced Configuration, we should just display any values received other than Namespace, Name, and Port for the specific Alertmanager endpoint (i.e. [`scheme`, `pathPrefix`, `tlsConfig`, etc.](https://github.com/coreos/prometheus-operator/blob/master/Documentation/api.md#alertmanagerendpoints))

#### Storage

If `spec.storage` is missing (or on creating a new Prometheus resource), there should be a button that says `Configure`. If it exists (i.e. modifying an existing resource), the radio button value mentioned in the next step will be determined based on whether `spec.storage.emptyDir` or `spec.storage.volumeClaimTemplate` exists; if both are defined, `spec.storage.emptyDir` will take priority.

Upon clicking on `Configure`, a radio button should be shown which has two options: `EmptyDir` or `VolumeClaimTemplate`. `EmptyDir` should be selected by default. Depending on which is clicked, the following should be shown:

##### EmptyDir
Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Medium | `spec.storage.emptyDir.medium` | Radio button for `Use nodes default medium` (i.e. "") or `Mount a tmpfs (RAM-backed filesystem)`  (i.e. "Memory") | ""
Size Limit | `spec.storage.emptyDir.sizeLimit` | String (Quantity) | nil

##### VolumeClaimTemplate
Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Metadata | `spec.storage.volumeClaimTemplate.metadata` | YAML | nil
Spec | `spec.storage.volumeClaimTemplate.spec` | YAML | nil

At the bottom, a button that says `Disable` should be shown that removes `spec.storage` entirely. After clicking on this button, `Configure` should be shown once again.

#### Secrets
Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Additional Scrape Configurations | .spec.additionalScrapeConfigs | See `Secret`
Additional AlertManager Configurations | .spec.additionalAlertManagerConfigs | See `Secret`
Additional AlertManager Relabel Configurations | .spec.additionalAlertRelabelConfigs | See `Secret`

### CRD: ServiceMonitor

Generates the scrape configuration of a Prometheus instance based on labeled Endpoints.

_Namespace Selectors Help Text: Allows you to restrict namespaces that this ServiceMonitor can monitor Services within. By default, the ServiceMonitor monitors all namespaces._

_Label Selectors Help Text: Allows you to specify which Services within the selected namespaces to monitor based on the labels on those Services. By default, no Services are monitored. _

Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Namespace Selector | `spec.namespaceSelector` |  See `NamespaceSelector` | nil
Labels Selector | `spec.selector` | See `LabelSelector` | nil
Job Label | `spec.jobLabel` | String | nil
Maximum Samples Per Scrape | `spec.sampleLimit` | uint64 | 

For Advanced Configuration, we should just display any values received other than Namespace Selector and Labels Selector and allow any YAML input.


If possible, we should provide links to all Services which match the Labels Selector within all Namespaces that match the Namespace Selector here.

### CRD: PodMonitor

Generates the scrape configuration of a Prometheus instance based on labeled Pods.

Header / Label Name | k8s YAML | Input | Default
---|---|---|---|

### CRD: PrometheusRule

Generates alerting / recording rules based on rule groups.

Header / Label Name | k8s YAML | Input | Default
---|---|---|---|

### CRD: AlertManager

Configures an AlertManager deployment, such as the one used in Alerting V2

Header / Label Name | k8s YAML | Input | Default
---|---|---|---|

### CRD: ThanosRules

Unused in Rancher Monitoring V2.