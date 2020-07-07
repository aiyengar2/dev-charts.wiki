# Questions

In the below UI specifications, any nil value mentioned is an optional setting and should ideally show a button that says `Configure` next to it. Once shown, users should be able to make it nil again by clicking on a button that says `Remove`.

## General
Question | Input | Default
---|---|---|
Cluster Type | Dropdown with `RKE Cluster`, `Managed Cluster`, `Other` | Should be selected based on cluster metadata
Name | String | `rancher-monitoring-v2`
Deployment Namespace | Dropdown of Namespaces with ability to specify new namespace | `cattle-monitoring`
Prometheus Port | Integer representing possible port values | `9090`
Apply Labels to All Resources | Ability to take in multiple key value pairs | `nil`

Note: We need the namespace ahead of time to configure the Prometheus Adapter deployment to point to the PrometheusOperator deployment. There should be UI validation to ensure that users cannot deploy to a different namespace than defined in the `Namespace` provided.

## Prometheus

Same fields as in https://github.com/rancher/dashboard/issues/803 under Prometheus -> all these valuess will be questions that point to fields in `.Value.prometheus.prometheusSpec`.

## Grafana
Question | Input | Default
---|---|---|
Admin Password | String | `prom-operator`


## Advanced Configuration

By default, all advanced configuration fields below should be hidden under a `Configure` button unless the user requests it.

### Namespaces
Should have a dropdown `Prometheus Operator Namespace Scope` that allows you to select between `Whitelist` and `Blacklist`. Blacklist should be selected by default with no namespaces selected.

Accordingly, the following should be displayed:

Whitelist:
Question | Input | Default
---|---|---|
Include Release Namespace? | Boolean | `true`
Additional Namespaces | Ability to checkmark multiple namespaces | nil

Blacklist:
Question | Input | Default
---|---|---|
Namespaces to Deny | Ability to checkmark multiple namespaces | nil


### ControlPlane and Etcd Monitoring

This configuration should disappear / be all false if the user selects that this is a `Managed Cluster`.

Question | Input | Default
---|---|---|
Enable Etcd Monitoring | Boolean | `true`
Enable Kube Scheduler Monitoring | Boolean | `true`
Enable Kube Controller Manager Monitoring | Boolean | `true`

### Resource Limits
Question | Input | Default
---|---|---|
Prometheus Operator | `Resource` | nil
Prometheus | `Resource` | nil

`Resource`:
Question | k8s yaml | Input | Default
---|---|---|---|
Limits | `.limits` | `cpu`: String <br>`memory`: String | nil
Requests | `.requests` | `cpu`: String <br>`memory`: String | nil

### Custom Metrics & Resource Metrics API
Question | Input | Default
---|---|---|
Enable Prometheus Adapter | Boolean | `true`

# Values.yaml template based on questions
commonLabels: {{ Labels To Apply To All Resources or {} }}

nameOverride: {{ Name }}

namespaceOverride: {{ Deployment Namespace }}


prometheusOperator.namespaces: {{  Prometheus Operator Namespace Scope == `Whitelist`, otherwise nil }}

prometheusOperator.namespaces.releaseNamespace: {{ Prometheus Operator Namespace Scope == `Whitelist` -> Include Release Namespace? }}

prometheusOperator.namespaces.additionalNamespaces: {{ Prometheus Operator Namespace Scope == `Whitelist` -> Additional Namespaces }}

prometheusOperator.denyNamespaces: {{ Prometheus Operator Namespace Scope == `Blacklist` -> Namespaces to Deny, otherwise nil }}

prometheusOperator.hostNetwork = {{ Cluster Type == `Managed Cluster` }}


prometheus-adapter.enabled: {{ Enable Prometheus Adapter }}

prometheus-adapter.prometheus.url: http://{{ Name }}-prometheus.{{ Deployment Namespace }}.svc

prometheus-adapter.prometheus.port: {{ Prometheus Port }}


rkeMonitoring.rkeMonitoringEtcd.enabled = {{ Cluster Type == `RKE Cluster` && Enable Etcd Monitoring }}

rkeMonitoring.rkeMonitoringScheduler.enabled = {{ Cluster Type == `RKE Cluster` && Enable Kube Scheduler Monitoring }}

rkeMonitoring.rkeMonitoringControllerManager.enabled = {{ Cluster Type == `RKE Cluster` && Enable Kube Controller Manager Monitoring }}


kubeEtcd.enabled = {{ Cluster Type == `Other` && Enable Etcd Monitoring }}

kubeScheduler.enabled = {{ Cluster Type == `Other` && Enable Kube Scheduler Monitoring }}

kubeControllerManager.enabled = {{ Cluster Type == `Other` && Enable Kube Controller Manager Monitoring }}


UI Stuff: https://github.com/rancher/dashboard/issues/803