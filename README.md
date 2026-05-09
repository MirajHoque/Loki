# Linux Log Monitoring Stack

A self-hosted log monitoring stack running on a single Ubuntu server using **Grafana Loki**, **Grafana Alloy**, and **Grafana**. Collects system logs, auth events, and application logs — queryable and visualized in real time.

---

## Stack Overview

```
[ Log Files on Disk ]
        ↓
  Grafana Alloy          — collects and ships logs
        ↓
  Grafana Loki           — stores and indexes logs
        ↓
  Grafana                — visualizes and queries logs
```

| Component | Role | Port |
|---|---|---|
| Grafana Alloy | Log collector (reads files, ships to Loki) | `12345` |
| Grafana Loki | Log storage and query engine | `3100` |
| Grafana | Dashboard and visualization UI | `3000` |

---

## Architecture

This is a **single-node monolithic setup** — all Loki components (distributor, ingester, compactor) run inside a single process. Suitable for a single server or development environment.

```
/var/log/*.log  ──┐
/var/log/syslog ──┤── Alloy (loki.source.file) ──► Loki :3100 ──► Grafana :3000
/var/log/auth.log─┘
```

---

## Prerequisites

- Ubuntu 22.04 or 24.04
- `sudo` access
- Grafana installed and running on port `3000`

---

## Installation

### 1. Install Loki

Download and install the Loki binary manually:

```bash
LOKI_VERSION=$(curl -s https://api.github.com/repos/grafana/loki/releases/latest \
  | grep '"tag_name"' | cut -d '"' -f 4)

cd /tmp
curl -LO "https://github.com/grafana/loki/releases/download/${LOKI_VERSION}/loki-linux-amd64.zip"
unzip loki-linux-amd64.zip
sudo mv loki-linux-amd64 /usr/local/bin/loki
sudo chmod +x /usr/local/bin/loki
```

Verify:
```bash
loki --version
```

### 2. Install Alloy

```bash
ALLOY_VERSION=$(curl -s https://api.github.com/repos/grafana/alloy/releases/latest \
  | grep '"tag_name"' | cut -d '"' -f 4)

cd /tmp
curl -LO "https://github.com/grafana/alloy/releases/download/${ALLOY_VERSION}/alloy-linux-amd64.zip"
unzip alloy-linux-amd64.zip
sudo mv alloy-linux-amd64 /usr/local/bin/alloy
sudo chmod +x /usr/local/bin/alloy
```

Verify:
```bash
alloy --version
```

---

## Configuration

### Loki

Config file location: `/etc/loki/local-config.yaml`

```yaml
# AUTH disabled
auth_enabled: false

server:
  http_listen_port: 3100

# Configure ingestor component of loki
ingester:
  # controls how the ingester joins the cluster,
  # registers itself, becomes active,
  # leaves the cluster, and manages ring membership
  lifecycler:
    address: 127.0.0.1 # network address ingester advertises to the cluster
    ring: # how loki distributes logs across ingesters
      kvstore: # defines where ring metadata is stored
        store: inmemory # stored in RAM (single node only)
      replication_factor: 1 # how many ingesters store a copy of each log stream
  chunk_idle_period: 3m  # flush chunk if no new logs for 3 minutes
  max_chunk_age: 1h      # force flush chunk after 1 hour regardless
  wal:
    dir: /var/lib/loki/wal # write-ahead log for crash recovery

# Define how logs are indexed and stored
schema_config:
  configs:
    - from: 2020-10-24
      store: tsdb                # index storage engine
      object_store: filesystem   # where log chunks are stored
      schema: v13                # loki internal schema version
      index:
        prefix: index_           # all index files start with index_
        period: 24h              # a new index file is created every 24h

storage_config:
  tsdb_shipper:
    active_index_directory: /var/lib/loki/index      # active index files
    cache_location: /var/lib/loki/tsdb-cache         # tsdb index cache
  filesystem:
    directory: /var/lib/loki/chunks                  # actual log chunks

# Data lifecycle control
limits_config:
  retention_period: 0 # 0 = keep logs forever
```

Create required directories:
```bash
sudo mkdir -p /var/lib/loki/index \
              /var/lib/loki/tsdb-cache \
              /var/lib/loki/chunks \
              /var/lib/loki/wal \
              /var/loki

sudo chown -R loki:loki /var/lib/loki
sudo chown -R loki:loki /var/loki
```

### Alloy

Config file location: `/etc/alloy/config.alloy`

```hcl
// STEP 1 — Find log files to watch
local.file_match "ubuntu_logs" {
  path_targets = [
    { "__path__" = "/var/log/*.log",    "job" = "var-logs"  },
    { "__path__" = "/var/log/syslog",   "job" = "syslog"    },
    { "__path__" = "/var/log/auth.log", "job" = "auth-log"  },
  ]
  sync_period = "5s" // check for new/removed files every 5 seconds
}

// STEP 2 — Tail the log files line by line
loki.source.file "log_scrape" {
  targets       = local.file_match.ubuntu_logs.targets
  tail_from_end = true // only read new logs, not historical
  forward_to    = [loki.write.local_loki.receiver]
}

// STEP 3 — Send logs to local Loki
loki.write "local_loki" {
  endpoint {
    url = "http://localhost:3100/loki/api/v1/push"
  }
}
```

---

## Systemd Services

### Loki service — `/etc/systemd/system/loki.service`

```ini
[Unit]
Description=Loki log aggregation system
After=network-online.target
Wants=network-online.target

[Service]
User=loki
Group=loki
ExecStart=/usr/local/bin/loki --config.file=/etc/loki/local-config.yaml
Restart=on-failure
RestartSec=5s
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

### Alloy service — `/etc/systemd/system/alloy.service`

```ini
[Unit]
Description=Grafana Alloy Collector
Wants=network-online.target
After=network-online.target
After=loki.service

[Service]
User=alloy
Group=alloy
Type=simple
ExecStart=/usr/local/bin/alloy run \
  /etc/alloy/config.alloy \
  --server.http-listen-address=0.0.0.0:12345
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### Enable and start services

```bash
# Create system users
sudo groupadd --system loki
sudo useradd --system --no-create-home --shell /bin/false --gid loki loki

sudo groupadd --system alloy
sudo useradd --system --no-create-home --shell /bin/false --gid alloy alloy

# Give alloy access to log files
sudo usermod -aG systemd-journal alloy
sudo chmod -R 755 /var/log

# Give alloy ownership of its config
sudo chown -R alloy:alloy /etc/alloy

# Reload and start
sudo systemctl daemon-reload

sudo systemctl enable loki
sudo systemctl start loki

sudo systemctl enable alloy
sudo systemctl start alloy
```

---

## Verify Everything is Running

```bash
# Check Loki
sudo systemctl status loki
curl http://localhost:3100/ready    # should return: ready

# Check Alloy
sudo systemctl status alloy
curl http://localhost:12345         # should return Alloy UI

# Check logs
sudo journalctl -u loki -n 50 --no-pager
sudo journalctl -u alloy -n 50 --no-pager
```

---

## Grafana Setup

1. Open Grafana at `http://localhost:3000`
2. Go to **Connections** → **Add new connection** → search for **Loki**
3. Set the URL to `http://localhost:3100`
4. Click **Save & Test** — should say "Data source connected"

### Import Dashboard

A pre-built dashboard is included at `loki-dashboard.json`.

1. Go to **Dashboards** → **New** → **Import**
2. Upload `loki-dashboard.json`
3. Select your Loki datasource
4. Click **Import**

### Dashboard Panels

| Panel | Type | What it shows |
|---|---|---|
| Total Log Volume | Chart | Log lines per minute by job |
| Error & Warning Count | Chart | ERROR (red) and WARN (orange) over time |
| SSH Login Attempts | Chart | Successful vs failed SSH logins |
| Sudo Usage | Chart | How often sudo is used |
| All System Logs | Log viewer | Raw syslog entries |
| Auth Logs | Log viewer | SSH and sudo events |
| Error Logs | Log viewer | Lines containing ERROR across all sources |

---

## Useful LogQL Queries

```logql
# All syslog entries
{job="syslog"}

# Only error level logs
{filename="/var/log/syslog"} |~ `level=(error|ERROR)`

# Failed SSH login attempts
{job="auth-log"} |= `Failed password`

# Successful SSH logins
{job="auth-log"} |= `Accepted publickey`

# Sudo usage
{job="auth-log"} |= `sudo`

# All errors across all sources
{job=~".+"} |~ "(?i)error"

# Log rate per job (for charts)
sum(rate({job=~".+"}[1m])) by (job)
```

---

## Directory Structure

```
/etc/loki/
└── local-config.yaml       # Loki configuration

/etc/alloy/
└── config.alloy            # Alloy configuration

/etc/systemd/system/
├── loki.service            # Loki systemd service
└── alloy.service           # Alloy systemd service

/var/lib/loki/
├── index/                  # Active tsdb index files
├── tsdb-cache/             # tsdb index cache
├── chunks/                 # Actual log chunk storage
└── wal/                    # Write-ahead log (crash recovery)

/var/loki/                  # Loki compactor working directory
```

---

## How It Works

**Write Ahead Log (WAL)** — every incoming log line is written to both RAM and the WAL on disk simultaneously. If Loki crashes before flushing chunks, it replays the WAL on restart and recovers all logs.

**Chunking** — logs accumulate in RAM and are flushed to disk as chunks either after `chunk_idle_period` (3 minutes of no new logs) or `max_chunk_age` (1 hour maximum).

**Labels** — every log line is tagged with labels (`job`, `filename`, `service_name`) that let you filter logs efficiently in Grafana without scanning all log content.

**inmemory KV store** — the ingester ring metadata is stored in RAM. On restart, the ring is rebuilt automatically. This is fine for a single node but not suitable for multi-node clusters.

---

## Troubleshooting

**Loki fails to start — permission denied**
```bash
sudo chown -R loki:loki /var/lib/loki
sudo chown -R loki:loki /var/loki
```

**Alloy not shipping logs**
```bash
sudo journalctl -u alloy -n 50 --no-pager
# Check Alloy can read log files
sudo -u alloy cat /var/log/syslog
```

**Validate Loki config**
```bash
loki -config.file=/etc/loki/local-config.yaml -verify-config
```

**Loki stuck in restart loop**
```bash
# Wait for systemd cooldown then restart
sudo systemctl restart loki
```