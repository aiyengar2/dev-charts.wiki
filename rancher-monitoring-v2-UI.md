## UI Elements

### UI Types

#### LabelSelector
k8s YAML | Input
---|---|
`*.matchLabels` | `key`: String <br> `value`: String
`*.matchExpressions` | `key`: String<br>`operator`: Dropdown (`In`, `NotIn`, `Exists` and `DoesNotExist`)<br>`values`: List of Strings. Only required to have at least one element if `operator` is `In` or `NotIn`, otherwise disabled.

When nil, the LabelSelector should be collapsed into a button with `Edit` labeled on it; if submitted without any values, it should submit an empty JSON dictionary {}.

#### NamespaceSelector
k8s YAML | Input | Default
---|---|---|
`any` | Boolean | True
`*.matchNames | Dropdown of namespaces in cluster | []

Only one of the two should be specified.

### Custom UI: Grafana Dashboard

A ConfigMap or Secret with a particular label `grafana_dashboard` that persists a Grafana dashboard.

Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Type | `kind` | Radio button for `ConfigMap` or `Secret` | `ConfigMap`
Labels | `metadata.labels.<key>` | `key`: String <br>`value`: String | `key`: `grafana_dashboard` <br>`value`: `1`
Dashboards | `data.<name>` (per dashboard) | `name`: String<br>`dashboard.json`: JSON | nil

There should be a `+` button under the Dashboards that allows users to submit multiple `name`:`dashboard.json` pairs. There should also be a `Remove` button on each Dashboard to allow them to be removed.

### Custom UI: Grafana Datasource

A ConfigMap or Secret with a particular label `grafana_datasource` that adds a Grafana datasource.

Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Type | `kind` | Radio button for `ConfigMap` or `Secret` | `Secret`
Labels | `metadata.labels.<key>` | `key`: String <br>`value`: String | `key`: `grafana_datasource` <br>`value`: `1`
Datasources | `data.<name>` (per datasource) | `name`: String<br>`datasource.yaml`: YAML | nil

There should be a `+` button under the Datasources that allows users to submit multiple `name`:`datasource.yaml` pairs. There should also be a `Remove` button on each Datasource to allow them to be removed.

On create/edit, user should be notified via banner that they need to restart their Grafana deployment to see changes (based on the [Grafana docs](https://github.com/helm/charts/tree/master/stable/grafana#sidecar-for-datasources)).

### CRD: Prometheus

Configures a Prometheus server deployment based on selected ServiceMonitors, PodMonitors, and PrometheusRules

#### Main Section

_Namespace Selectors Help Text: Allows you to select resources from namespaces by labels attached to namespaces. If not configured, the namespace of the Prometheus CRD is selected._

_Label Selectors Help Text: Allows you to filter resources within the selected namespaces by labels attached to the resource. If not configured, all resources are selected in the selected namespaces._

If either the `Namespace Selector` or `Labels Selectors` are nil, a button should be shown next to them that says `Configure`. If they are not nil, there should be a button shown underneath them that lets you `Remove` them.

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

There should be a `+` button under the AlertManagers that allows users to submit multiple create more AlertManager configurations. There should also be a `Remove` button on each AlertManager to allow them to be removed.

For Advanced Configuration, we should just display any values received other than `spec.alerting.alertmanagers[i].namespace`, `spec.alerting.alertmanagers[i].name`, and `spec.alerting.alertmanagers[i].port` for each Alertmanager endpoint (i.e. [`spec.alerting.alertmanagers[i]scheme`, `spec.alerting.alertmanagers[i]pathPrefix`, `spec.alerting.alertmanagers[i]tlsConfig`, etc.](https://github.com/coreos/prometheus-operator/blob/master/Documentation/api.md#alertmanagerendpoints)). Any YAML that does not have those keys should be allowed.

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

At the bottom, a button that says `Remove` should be shown that removes `spec.storage` entirely. After clicking on this button, `Configure` should be shown once again.

#### Secrets
Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Additional Scrape Configurations | .spec.additionalScrapeConfigs | `name`: String <br> `key`: String | nil
Additional AlertManager Configurations | .spec.additionalAlertManagerConfigs | `name`: String <br> `key`: String | nil
Additional AlertManager Relabel Configurations | .spec.additionalAlertRelabelConfigs | `name`: String <br> `key`: String | nil

If nil, each of these configurations should show a button that says `Configure` that, when clicked on, shows the fields above. If not nil, there should be a button that says `Remove` that allows you to remove the configuration.

If possible, name should be represented by a dropdown with the names of all the keys in the same namespace as the Prometheus CRD and key should be represented as a dropdown with the list of keys in the Secret selected in name. If this is not possible, string inputs for both values should be good, as represented above.

### CRD: ServiceMonitor

Generates the scrape configuration of a Prometheus instance based on labeled Services.

_Namespace Selectors Help Text: Allows you to restrict namespaces of Service resources that can be monitored. By default, the ServiceMonitor monitors all namespaces._

_Label Selectors Help Text: Allows you to identify Services to monitor by the labels on each Service. By default, no Services are monitored._

Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Namespace Selector | `spec.namespaceSelector` |  See `NamespaceSelector` | nil
Labels Selector | `spec.selector` | See `LabelSelector` | nil
Endpoints | `spec.endpoints` | YAML | nil
Job Label | `spec.jobLabel` | String | nil
Maximum Samples Per Scrape | `spec.sampleLimit` | uint64 | 

For Advanced Configuration, we should just display any values received other than `spec.namespaceSelector`, `spec.selector`, `spec.endpoints`, `spec.jobLabel`, and `spec.sampleLimit`. Any YAML that does not have those keys should be allowed
If possible, we should provide links to all Services which match the Labels Selector within all Namespaces that match the Namespace Selector here.

### CRD: PodMonitor

Generates the scrape configuration of a Prometheus instance based on labeled Pods.

_Namespace Selectors Help Text: Allows you to restrict namespaces of Pod resources that can be monitored. By default, the PodMonitor monitors all namespaces._

_Label Selectors Help Text: Allows you to identify Pods to monitor by the labels on each Pod. By default, no Pods are monitored._

Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Namespace Selector | `spec.namespaceSelector` |  See `NamespaceSelector` | nil
Labels Selector | `spec.selector` | See `LabelSelector` | nil
Endpoints | `spec.podMetricsEndpoints` | YAML | nil
Job Label | `spec.jobLabel` | String | nil
Maximum Samples Per Scrape | `spec.sampleLimit` | uint64 | 

For Advanced Configuration, we should just display any values received other than `spec.namespaceSelector`, `spec.selector`, `spec.podMetricsEndpoints`, `spec.jobLabel`, and `spec.sampleLimit`. Any YAML that does not have those keys should be allowed
If possible, we should provide links to all Pods which match the Labels Selector within all Namespaces that match the Namespace Selector here.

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