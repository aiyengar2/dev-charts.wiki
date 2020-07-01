## UI Elements

Any nil value mentioned here is optional and should ideally show a button that says `Configure` next to it. Once shown, users should be able to make it nil again by clicking on a button that says `Remove`.

### UI Types

#### LabelSelector
Default is nil. If nil, this should submit {}.

Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Match Labels | `*.matchLabels` | `key`: `value` inputs | nil
Match Expressions | `*.matchExpressions` | `key`: String<br>`operator`: Dropdown (`In`, `NotIn`, `Exists` and `DoesNotExist`)<br>`values`: List of Strings. Only required to have at least one element if `operator` is `In` or `NotIn`, otherwise disabled. | nil

#### NamespaceSelector
Header / Label Name |  k8s YAML | Input | Default
---|---|---|---|
Use All Namespaces | `any` | Boolean | True
Whitelist of Namespaces | `*.matchNames` | Ability to select multiple namespaces within a cluster (Dropdown) | nil

If `Use All Namespaces` is selected, `Whitelist of Namespaces` should be disabled.

### Custom UI: Grafana Dashboard

A ConfigMap or Secret with a particular label `grafana_dashboard` that persists a Grafana dashboard.

Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Type | `kind` | Radio button for `ConfigMap` or `Secret` | `ConfigMap`
Labels | `metadata.labels.<key>` | `key`: `value` inputs | `grafana_dashboard`:`1`

#### Dashboards
Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Filename | `data.<name>` | String (needs to be acceptable as k8s key, so no spaces) | `dashboard.json`
Dashboard JSON | Value at `data.<name>` | JSON | nil

There should be a `+` button under the Dashboards that allows users to submit multiple `name`:`dashboard.json` pairs. There should also be a `Remove` button on each Dashboard to allow them to be removed.

### Custom UI: Grafana Datasource

A ConfigMap or Secret with a particular label `grafana_datasource` that adds a Grafana datasource.

Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Type | `kind` | Radio button for `ConfigMap` or `Secret` | `Secret`
Labels | `metadata.labels.<key>` | `key`: `value` inputs | `grafana_datasource`: `1`

#### Datasources
Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Filename | `data.<name>` | String (needs to be acceptable as k8s key, so no spaces) | `datasource.yaml`
Datasource | Value at `data.<name>` | YAML | nil

There should be a `+` button under the Datasources that allows users to submit multiple `name`:`datasource.yaml` pairs. There should also be a `Remove` button on each Datasource to allow them to be removed.

On create/edit, user should be notified via banner that they need to restart their Grafana deployment to see changes (based on the [Grafana docs](https://github.com/helm/charts/tree/master/stable/grafana#sidecar-for-datasources)).

### CRD: Prometheus

Configures a Prometheus server deployment based on selected ServiceMonitors, PodMonitors, and PrometheusRules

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

#### AlertManagers (default is empty list)
Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Namespace | `spec.alerting.alertmanagers[i].namespace` | Dropdown list of namespaces with ability to supply free-form text | `cattle-monitoring`
Name | `spec.alerting.alertmanagers[i].name` | Dropdown list of names of AlertManagers within the selected namespace with ability to supply free-form text; should be disabled if namespace is not selected yet | `cattle-monitoring`
Port | `spec.alerting.alertmanagers[i].port` | Integer | 9093
Scheme | `.spec.alerting.alertmanagers[i].scheme` | Dropdown of `http` or `https` | nil
Path Prefix | `.spec.alerting.alertmanagers[i].pathPrefix` | String | nil
TLS Config | `.spec.alerting.alertmanagers[I].tlsConfig` | YAML | nil
Bearer Token File for AlertManager | `.spec.alerting.alertmanagers[I].bearerTokenFile` | String | nil

There should be a `+` button under the AlertManagers that allows users to submit multiple create more AlertManager configurations. There should also be a `Remove` button on each AlertManager to allow them to be removed.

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
Labels Selector | `spec.selector` | See `LabelSelector` | {}
Endpoints | `spec.endpoints` | YAML | Empty
Job Label | `spec.jobLabel` | String | nil
Target Labels | `spec.targetLabels` | List of Strings | nil
Pod Target Labels | `spec.podTargetLabels` | List of Strings | nil
Maximum Samples Per Scrape | `spec.sampleLimit` | uint64 | nil

If possible, we should provide links to all Services which match the Labels Selector within all Namespaces that match the Namespace Selector here.

### CRD: PodMonitor

Generates the scrape configuration of a Prometheus instance based on labeled Pods.

_Namespace Selectors Help Text: Allows you to restrict namespaces of Pod resources that can be monitored. By default, the PodMonitor monitors all namespaces._

_Label Selectors Help Text: Allows you to identify Pods to monitor by the labels on each Pod. By default, no Pods are monitored._

Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Namespace Selector | `spec.namespaceSelector` |  See `NamespaceSelector` | nil
Labels Selector | `spec.selector` | See `LabelSelector` | {}
Endpoints | `spec.podMetricsEndpoints` | YAML | Empty
Job Label | `spec.jobLabel` | String | nil
Pod Target Labels | `spec.podTargetLabels` | List of Strings | nil
Maximum Samples Per Scrape | `spec.sampleLimit` | uint64 | nil

If possible, we should provide links to all Pods which match the Labels Selector within all Namespaces that match the Namespace Selector here.

### CRD: PrometheusRule

Generates alerting / recording rules based on rule groups.

#### Rule Groups (default is empty list)
Header / Label Name | k8s YAML | Input | Default
---|---|---|---|
Name | `spec.groups[i].name` | String | Empty
Rules | `spec.groups[i].rules` | `See Rule` | [] (On the UI, this should show `+` button for each entry)
Interval | `spec.groups[i].interval` |  String | nil
Partial Response Strategy | `spec.groups[I].partialResponseStrategy` |  String | nil

There should be a `+` button under the Rule Groups that allows users to create more groups. There should also be a `Remove` button on each Rule Group to allow them to be removed.

#### Rule

Each Rule should show a Radio Button with three options:
- Alerting Rule
- Recording Rule
- Custom

If Custom is Selected, all fields below should be shown. Otherwise, the following options should be shown:

Header / Label Name | k8s YAML | Input | Default | Alerting, Recording, or Both?
---|---|---|---|---|
Time Series Record Name | `*.record` | String | Empty | Recording
Alert Name | `*.alert` | String | Empty | Alerting
PromQL Expression | `*.expr` | String | Empty | Both
Wait To Fire Alert For | `*.for` | String | `0s` | Alerting
Labels | `*.labels` | `key`: `value` inputs | nil | Both
Annotations | `*.annotations` | `key`: `value` inputs | nil | Alerting

There should be a `+` button for the Rules that allows users to create more rules. There should also be a `Remove` button on each Rule to allow them to be removed.
### CRD: AlertManager

Configures an AlertManager deployment, such as the one used in Alerting V2

No Special UI Required.

### CRD: ThanosRules

No Special UI Required.