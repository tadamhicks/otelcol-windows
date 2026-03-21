# OpenTelemetry Collector for Windows — groundcover Integration

This repository contains a ready-to-use OpenTelemetry (OTel) Collector configuration and a pre-built groundcover dashboard for Windows hosts. It collects system metrics, Windows performance counters, and Windows Event Logs, then exports everything to [groundcover](https://groundcover.com) via OTLP/HTTP.

## What This Config Collects

| Pipeline | Signal | Sources |
|---|---|---|
| `metrics/host` | Metrics | Host metrics (memory, disk, filesystem, network, paging), Windows perf counters (CPU, memory, disk) |
| `metrics/self` | Metrics | Collector self-monitoring via Prometheus scrape |
| `logs` | Logs | Windows Event Log — System and Application channels |

### Key Processing

- **Resource attributes** — Every signal is tagged with `service.name`, `env_name`, and `host.name` (resolved from `%COMPUTERNAME%`).
- **Log enrichment** — Event ID, provider name, and severity are normalized; noisy internal attributes are stripped.
- **Memory limiter** — Caps collector memory at 512 MiB with a 128 MiB spike buffer.
- **Batching** — Telemetry is batched (1024 items, 10 s timeout) before export to reduce network overhead.

## Prerequisites

- **Windows Server 2016+** or **Windows 10+**
- **Administrator access** (required for the MSI installer and to read Event Logs)
- A **groundcover Ingestion Key** (create one in the groundcover UI) and your ingest endpoint URL

## Getting Started

### 1. Download the OpenTelemetry Collector

Download the latest **Windows MSI** installer from the official releases page:

> <https://github.com/open-telemetry/opentelemetry-collector-releases/releases>

Choose the **`otelcol-contrib`** distribution — it includes the `windowsperfcounters`, `windowseventlog`, and `hostmetrics` receivers used by this config.

Look for the asset named:

```
otelcol-contrib_<version>_windows_amd64.msi
```

### 2. Install the Collector

Open **PowerShell as Administrator** and run:

```powershell
msiexec /i "otelcol-contrib_<version>_windows_amd64.msi" /quiet
```

The MSI installs the collector as a Windows Service (`otelcol-contrib`) and places files under:

```
C:\Program Files (x86)\OpenTelemetry Collector\
```

### 3. Deploy the Configuration

The default config file used by the collector service is located at:

```
C:\Program Files (x86)\OpenTelemetry Collector\config.yaml
```

Replace it with the `config.yaml` from this repository:

```powershell
Copy-Item .\config.yaml "C:\Program Files (x86)\OpenTelemetry Collector\config.yaml" -Force
```

### 4. Set Your groundcover Ingestion Key

You need an **Ingestion Key** from groundcover — this is different from a regular API key. Generate one from the groundcover UI under your organization's ingestion settings.

Open the config file:

```powershell
notepad "C:\Program Files (x86)\OpenTelemetry Collector\config.yaml"
```

Find the `otlphttp/groundcover` exporter section and set your Ingestion Key and endpoint:

```yaml
exporters:
  otlphttp/groundcover:
    endpoint: https://example.platform-dev.grcv.io   # your groundcover ingest URL
    headers:
      apikey: "<YOUR_INGESTION_KEY>"                  # groundcover Ingestion Key (not a regular API key)
```

### 5. Restart the Collector Service

```powershell
Restart-Service otelcol-contrib
```

### 6. Verify It's Running

Check the service status:

```powershell
Get-Service otelcol-contrib
```

Hit the health-check endpoint:

```powershell
Invoke-RestMethod http://127.0.0.1:13133
```

Review the collector logs:

```powershell
Get-WinEvent -LogName Application -MaxEvents 20 | Where-Object { $_.ProviderName -like "*otelcol*" }
```

## groundcover Dashboard

This repository includes a pre-built **`dashboard.json`** that creates a "Windows Host Health" dashboard in groundcover. It visualizes all the metrics and logs collected by `config.yaml` across six sections:

| Section | Widgets |
|---|---|
| **Fleet Overview** | Active host count, avg CPU %, avg available memory, min disk free %, disk queue alerts, error/warning log count |
| **Fleet Trends** | Time-series charts for CPU utilization, available memory, page faults/sec, and disk queue length across all hosts |
| **Per-Host Drilldown** | Stat panels and time-series for CPU, memory breakdown (used vs free), disk I/O bytes/sec, network I/O, and paging operations — filtered by `$host` |
| **Filesystem & Network State** | Filesystem usage bar chart and TCP connection states by host |
| **Windows Event Logs** | Log volume by level, log volume over time, errors by provider, distribution by channel, and a recent events table |
| **OTel Collector Self-Monitoring** | Metric points sent/sec, log records sent/sec, collector memory RSS, exporter queue utilization, and uptime |

The dashboard includes three template variables (`$host`, `$disk_instance`, `$channel`) that auto-populate from your data for easy filtering.

### Importing the Dashboard

1. Open the groundcover UI and navigate to **Dashboards**
2. Click **New Dashboard** and select **Import from JSON**
3. Upload or paste the contents of `dashboard.json` from this repository
4. The dashboard will immediately begin rendering data from any Windows hosts reporting with `env_name: "win"`

## Configuration Reference

### Editing the Config

The config file lives at:

```
C:\Program Files (x86)\OpenTelemetry Collector\config.yaml
```

After any edit, restart the service to pick up changes:

```powershell
Restart-Service otelcol-contrib
```

### Common Customizations

| What | Where in config | Example change |
|---|---|---|
| Collection frequency | `collection_interval` on each receiver | Change `30s` to `60s` to reduce volume |
| Monitored disk instances | `windowsperfcounters/disk → instances` | Add `"E:"` if you have an extra drive |
| Resource tags | `resource/common → attributes` | Change `env_name` from `"win"` to `"production"` |
| Export destination | `otlphttp/groundcover → endpoint` | Point to a different groundcover environment |
| Memory limit | `memory_limiter → limit_mib` | Raise to `1024` on high-throughput hosts |
| Debug output | `debug` exporter in pipeline `exporters` lists | Remove `debug` from pipelines to silence stdout logs |

### Pipelines at a Glance

```
 ┌─ hostmetrics/system ──────┐
 ├─ windowsperfcounters/cpu ─┤  → memory_limiter → resource/common → batch → otlphttp/groundcover
 ├─ windowsperfcounters/mem ─┤                                             → debug
 └─ windowsperfcounters/disk ┘

 ┌─ prometheus/self ─────────┐  → memory_limiter → resource/self   → batch → otlphttp/groundcover

 ┌─ windowseventlog/system ──┐  → memory_limiter → filter/drop_self_logs
 └─ windowseventlog/app ─────┘    → transform/windows_logs → resource/common → batch
                                    → otlphttp/groundcover
                                    → debug
```

## Troubleshooting

| Symptom | What to check |
|---|---|
| Service won't start | Run `otelcol-contrib.exe --config config.yaml` manually from the install directory to see startup errors |
| No data in groundcover | Confirm the Ingestion Key and endpoint are correct; check that outbound HTTPS (443) is not blocked |
| High memory usage | Lower `limit_mib` or reduce `send_batch_max_size` |
| Missing perf counters | Run `typeperf -qx` in cmd to list available counters on the host; counter names are locale-dependent |
| Event Log permission denied | Ensure the service runs as `Local System` or an account with Event Log Reader rights |

## Uninstalling

```powershell
msiexec /x "otelcol-contrib_<version>_windows_amd64.msi" /quiet
```

Or remove via **Settings → Apps & Features → OpenTelemetry Collector**.
