# Apache APISIX Demo & Presentation Runbook (PowerShell)
## Pre-Presentation Build Steps
### Build / Start Clean Before Going Live
```powershell
docker compose down -v
docker compose up -d
docker compose ps
```

---

## Section 1 & 2: Baseline Route & Web GUI

### Create Route `1` (`/anything/*` -> `backend:80`)
```powershell
curl.exe -X PUT "http://127.0.0.1:9180/apisix/admin/routes/1" -H "X-API-KEY: edd1c9f034335f136f87ad84b625c8f1" -H "Content-Type: application/json" -d '{"uri": "/anything/*", "upstream": {"type": "roundrobin", "nodes": {"backend:80": 1}}}'
```

### Test baseline gateway routing
```powershell
curl.exe -i "http://127.0.0.1:9080/anything/hello"
```

### Show Web Dashboard (Control Plane Sync)
- Open `http://127.0.0.1:9180/ui` in the browser.
- Log in with API key.
- Show Route `1` synced via `etcd`.

---

## Section 3: Authentication (`key-auth` + Consumers)

### Create Consumer `some_user`
```powershell
curl.exe -X PUT "http://127.0.0.1:9180/apisix/admin/consumers" -H "X-API-KEY: edd1c9f034335f136f87ad84b625c8f1" -H "Content-Type: application/json" -d '{"username": "some_user", "plugins": {"key-auth": {"key": "some_user_secret"}}}'
```

### Create protected Route `2` (`/secure/*` rewritten to `/$1` on `backend:80`)
```powershell
curl.exe -X PUT "http://127.0.0.1:9180/apisix/admin/routes/2" -H "X-API-KEY: edd1c9f034335f136f87ad84b625c8f1" -H "Content-Type: application/json" -d '{"uri": "/secure/*", "plugins": {"key-auth": {}, "proxy-rewrite": {"regex_uri": ["^/secure/(.*)", "/$1"]}}, "upstream": {"type": "roundrobin", "nodes": {"backend:80": 1}}}'
```
- Add `"header": "apikey"` in the plugin's configuration if doing it from the GUI (in case it cannot be saved).
- Add Consumer Restriction plugin if needed to block certain consumers:
```powershell
"consumer-restriction": {
        "type": "consumer_name",
        "whitelist": ["alice"]
      }
```

### Test unauthenticated (`401`) vs. authenticated (`200`)
```powershell
curl.exe -i "http://127.0.0.1:9080/secure/get"
curl.exe -i "http://127.0.0.1:9080/secure/get" -H "apikey: some_user_secret"
```

---

## Section 4A: Rate Limiting (`limit-count`)

### Hot-patch Route `1` (3 requests per 10 seconds)
```powershell
curl.exe -X PATCH "http://127.0.0.1:9180/apisix/admin/routes/1" -H "X-API-KEY: edd1c9f034335f136f87ad84b625c8f1" -H "Content-Type: application/json" -d '{"plugins": {"limit-count": {"count": 3, "time_window": 10, "rejected_code": 429, "rejected_msg": "Rate limit exceeded - slow down!"}}}'
```

### Trigger `429 Too Many Requests` live
```powershell
1..5 | ForEach-Object { $raw = curl.exe -s -w "Request $_ -> HTTP %{http_code}`n" "http://127.0.0.1:9080/anything/test" ; Write-Output "===== REQUEST $_ DATA: $raw`n"}
```

---

## Section 4B: Canary Release (`traffic-split`)

### Create Route `3` (`/canary`) splitting 80% to `backend:80` and 20% to `backend-v2:5678`
```powershell
curl.exe -X PUT "http://127.0.0.1:9180/apisix/admin/routes/3" -H "X-API-KEY: edd1c9f034335f136f87ad84b625c8f1" -H "Content-Type: application/json" -d '{"uri": "/canary", "upstream": {"type": "roundrobin", "nodes": {"backend:80": 1}}, "plugins": {"proxy-rewrite": {"uri": "/get"}, "traffic-split": {"rules": [{"weighted_upstreams": [{"upstream": {"type": "roundrobin", "nodes": {"backend-v2:5678": 1}}, "weight": 20}, {"weight": 80}]}]}}}'
```

### Send 10 requests to observe the 80/20 split
```powershell
1..10 | ForEach-Object { curl.exe -s "http://127.0.0.1:9080/canary" | Select-String -Pattern "BACKEND V2|""url"":" | Select-Object -First 1 }
```

---

## Section 5: Observability

### Enable Prometheus Metrics Globally

```powershell
curl.exe -X PUT "[http://127.0.0.1:9180/apisix/admin/global_rules/1](http://127.0.0.1:9180/apisix/admin/global_rules/1)" `
  -H "X-API-KEY: edd1c9f034335f136f87ad84b625c8f1" `
  -H "Content-Type: application/json" `
  -d '{"plugins": {"prometheus": {}}}'
```

### Generate Traffic and Inspect Prometheus Metrics

```powershell
curl.exe -i "http://127.0.0.1:9080/anything/asdasd"

curl.exe -fsS "[http://127.0.0.1:9091/apisix/prometheus/metrics](http://127.0.0.1:9091/apisix/prometheus/metrics)" |
  Select-String -Pattern "apisix_http_status"
```

### Key Grafana Graphics
In Grafana (`http://127.0.0.1:3000`, `Last 5m` or `Last 15m` window, `5s` auto-refresh), create time-series panels using these metrics and queries:

- **HTTP Status Rate (`200` vs `429`):** Shows normal traffic alongside rate-limit rejections when `limit-count` triggers.
  - Metric: `apisix_http_status`
  - Query: `sum by (route, code) (rate(apisix_http_status[15s]))`
- **Traffic / Bandwidth (`ingress` & `egress`):** Shows data volume moving through routes and backends during traffic bursts or canary splits.
  - Metric: `apisix_bandwidth`
  - Query: `sum by (route, type) (rate(apisix_bandwidth[15s]))`
- **Average Request Latency:** Shows gateway and upstream response times per route.
  - Metrics: `apisix_http_latency_sum`, `apisix_http_latency_count`
  - Query: `sum by (route) (rate(apisix_http_latency_sum[15s])) / clamp_min(sum by (route) (rate(apisix_http_latency_count[15s])), 1)`
- **Active Gateway Connections (Optional Gauge/Stat):** Shows live connection load on APISIX.
  - Metric: `apisix_nginx_http_current_connections`