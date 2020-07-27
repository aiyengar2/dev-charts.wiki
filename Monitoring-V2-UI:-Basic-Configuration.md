#### Prometheus

Header / Label Name | k8s YAML | Description | Input | Default
---|---|---|---|---|
Retention | `prometheus.prometheusSpec.retention` | Time duration Prometheus shall retain data for | `string` | `10d`
Retention Size | `prometheus.prometheusSpec.retentionSize` | Used Storage Prometheus shall retain data for | `string` | `50Gib`

Header / Label Name | k8s YAML | Description | Input | Default
---|---|---|---|---|
Access Modes | `prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.accessModes` | N/A | `ReadWriteOnce`, `ReadOnlyMany`, `ReadWriteMany` | `null`
Storage Class | `prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.storageClassName` | N/A | `storageclass` | `null`
Volume Mode | `prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.volumeMode` | N/A | `Filesystem`,`Block` | `null`
Volume Name | `prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.volumeName` | N/A | `string` | `null`
Size | `prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage` | N/A | `string` | `null`
Selector | `prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.selector` | Configures which volumes to consider for binding based on the labels attached to them | `string` | `null`

