# grafana-alloy-config

```yaml
prometheus.exporter.unix "node" {
}


prometheus.scrape "node_metrics" {
  targets    = prometheus.exporter.unix.node.targets
  scrape_interval = "15s"
  forward_to = [prometheus.remote_write.mimir.receiver]
}


prometheus.remote_write "mimir" {
  endpoint {
    url = "http://192.168.23.52:9009/api/v1/push"

    headers = {
      "X-Scope-OrgID" = "demo",
    }
  }
}
```
