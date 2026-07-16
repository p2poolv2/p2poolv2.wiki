P2Poolv2 has a grafana dashboard and a block explorer. They serve
different functions.

This page captures the features each of these tools provide.

## Block Explorer

| Status                   | Type       | CLI  | Dashboard |
|--------------------------|------------|------|-----------|
| Chain tip, block, height |            | yes  | yes       |
| Total work               |            | yes  | yes       |
| Coinbase                 |            | tod  | todo      |
| /blockhash with txs      |            | yes  | todo      |
| /height with txs         |            | yes  | todo      |
| /txid                    |            | todo | todo      |
| /dag /chain              | Draw graph | skip | todo      |

## Grafana Dashboard

### Node metrics

| Metric                        | Metric type | Available |
|-------------------------------|-------------|-----------|
| Hashrates                     | --          | --        |
| Individual miner hashrate     | Timeseries  | yes       |
| User agg hashrate             | Timeseries  | yes       |
| Node agg hashrate             | Timeseries  | yes       |
| Hashrate distribition by user | Pie chart   | yes       |
| Highest Difficulty            |             |           |
| Individual miners             | Timeseries  | yes       |
| Max for User                  | Timeseries  | yes       |
| Max for Node                  | Timeseries  | yes       |
| Uptime                        | Value       | yes       |
| Number of miners              | Value       | no        |

### Pool metrics

| Metric                           | Metric type | Available       |
|----------------------------------|-------------|-----------------|
| Bitcoin blocks found             | ?           |                 |
| Pool difficulty                  | Time series | No              |
| Coinbase distribution by address | Pie chart   | Yes             |
| Hashrate distribution by address | Pie chart   | No              |
| Effort into the current block    | Guage       | Yes             |
| Average effort in last 50 blocks | Guage       | Not planned yet |

## Setup Prometheus and Grafana

Prometheus + Grafana dashboards for monitoring a P2Poolv2 node from the metrics
it exposes at `/metrics`. There are two ways to use them:

- **Docker Compose** -- a self-contained Prometheus + Grafana stack that
  auto-provisions everything (fastest way to try them).
- **Import into your own Grafana + Prometheus** -- for an existing monitoring
  setup, and the path for exposing dashboards publicly.

## Dashboards

| Dashboard | Shows |
|---|---|
| Pool Stats | Pool-wide hashrate, block effort, blocks found, latest coinbase split. Not tied to your local miners. |
| Node | This node's accepted/rejected shares, uptime, best share, connected users/workers, per-worker hashrate. |
| Users and Workers | Per-miner drill-down, selected from a dropdown of all addresses. |
| Users and Workers (Private) | Same, but you type your own address (no dropdown listing every miner). |

Each dashboard exists in two forms in this repo:

| File                                   | Purpose                                                                                                                                                                                                                                              |
|----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `dashboards/<name>-provision.json`     | Provisioning source. Uses a `${datasource}` template variable so it works both when provisioned and when imported into any Grafana. Loaded automatically by the Docker stack.                                                                        |
| `dashboards-public/<name>-public.json` | Import copy with no template variables and no Grafana expressions, so it can be shared read-only via **Share externally**. Only `pool` and `node` have a public copy (the users dashboards rely on per-miner variables that public sharing forbids). |

## Prerequisites

A running P2Poolv2 node exposing its metrics API. In the node config:

```toml
[api]
hostname   = "0.0.0.0"   # reachable by Prometheus, not just localhost
port       = 46884
auth_user  = "p2poolv2"
auth_token = "..."        # token for the password Prometheus uses (see prometheus.yml)
```

`hostname = "0.0.0.0"` matters: if the node binds `127.0.0.1`, a Prometheus
running in Docker (or on another host) cannot reach it.

Quick check that metrics are served:

```shell
curl -su p2poolv2:p2poolv2 http://localhost:46884/metrics | head
```

## Option A -- Docker Compose stack

Brings up Prometheus (`:9090`) and Grafana (`:3000`), both pre-configured.

```shell
cd docker
docker compose -f docker-compose.metrics.yml up -d
```

- Grafana: http://localhost:3000 -- login `admin` / `admin` (anonymous viewing
  is also enabled).
- The provisioned datasource, dashboard provider, and all `dashboards/*-provision.json`
  load automatically. Home dashboard is **Pool Stats**.
- Prometheus scrapes `p2pool:46884` (in-network) and `host.docker.internal:46884`
  (a node on your host), every 5s, at `/metrics`, with basic auth
  `p2poolv2:p2poolv2` -- see `prometheus/prometheus.yml`.

Confirm the scrape target is healthy at
http://localhost:9090/targets (the `p2pool` job should be `UP`).

How provisioning is wired (no per-file list -- Grafana globs the folder):

```
prometheus/grafana/dashboards/*-provision.json
  --(compose mount)--> /var/lib/grafana/dashboards
     --(provisioning/dashboards/dashboards.yml points here)--> provisioned
```

The `dashboards-public/` folder is deliberately *not* mounted, so public copies
never appear in the stack automatically -- they are import-only.

Stop / reset:

```shell
docker compose -f docker-compose.metrics.yml down       # stop, keep data
docker compose -f docker-compose.metrics.yml down -v     # stop, wipe Prometheus + Grafana volumes
```

## Option B -- Import into your own Grafana + Prometheus

### 1. Scrape the node in Prometheus

Add a job to your `prometheus.yml` (adjust host/port/credentials):

```yaml
scrape_configs:
  - job_name: "p2pool"
    scrape_interval: 5s
    metrics_path: "/metrics"
    static_configs:
      - targets: ["YOUR_NODE_HOST:46884"]
    basic_auth:
      username: "p2poolv2"
      password: "p2poolv2"
```

### 2. Import the dashboards

In Grafana: **Dashboards -> New -> Import**, upload a file from
`dashboards-public/` (`pool-public.json`, `node-public.json`), and pick your
Prometheus datasource at the `DS_PROMETHEUS` prompt.

Import the `*-public.json` copies (not the provisioning ones): they carry no
`${datasource}` variable, so they bind cleanly to whatever datasource you
select, and they contain no expression panels, so they are eligible for public
sharing.

## Making dashboards public (read-only)

After importing a `*-public.json` dashboard: open it, **Share -> Public dashboard
-> Enable**. Grafana produces a token URL that requires no login and exposes only
that one dashboard. This is why only the variable-free `-public` copies work
here -- shared dashboards reject template variables and expression datasources.
