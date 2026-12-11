# Monitoring Stack

**Self-hosted Infrastructure Monitoring & Observability Platform**

A Docker Compose-based monitoring stack for Linux servers and Docker environments, combining metrics, logs, distributed tracing, infrastructure monitoring, and alert notifications in one place.

Built around the Grafana ecosystem, with support for deployment via IP address, virtual machine network, or a custom domain with automatic HTTPS.
***
## Architecture

```mermaid
flowchart TB
    A["Infrastructure<br/>Linux / Docker / Apps"]

    A --> B["Metrics"]
    A --> C["Logs"]
    A --> D["Traces"]

    B --> E["Prometheus"]
    C --> F["Fluent Bit"]
    D --> G["OpenTelemetry"]

    E --> H["Exporters"]
    F --> I["Loki"]
    G --> J["Tempo"]

    H --> K["Grafana"]
    I --> K
    J --> K

    K --> L["Dashboards & Alerts"]
    L --> M["Alertmanager"]
    M --> N["Telegram"]

    classDef infra fill:#263445,stroke:#64748b,color:#fff
    classDef metrics fill:#1b4332,stroke:#2d9d65,color:#fff
    classDef logs fill:#49351b,stroke:#d69e36,color:#fff
    classDef traces fill:#35245c,stroke:#9873dc,color:#fff
    classDef alert fill:#512b35,stroke:#e06c75,color:#fff

    class A infra
    class B,E,H metrics
    class C,F,I logs
    class D,G,J traces
    class K,L,M,N alert
```

### Technology Stack
Component | Purpose
| -- | -- |
Prometheus | Metrics collection and alert evaluation
Grafana | Dashboards and visualization
Node | Exporter	Linux host metrics
cAdvisor | Docker container metrics
Blackbox | Exporter	HTTP, TCP and ICMP probing
Loki | Log aggregation
Fluent Bit | Log collection and forwarding
Tempo | Distributed tracing backend
OpenTelemetryCollector | Telemetry ingestion and processing
Alertmanager | Alert routing and notifications
Caddy | Reverse proxy and automatic HTTPS

### Features

- Infrastructure monitoring for Linux servers.
- Docker container monitoring.
- Centralized collection of system and container logs.
- Distributed tracing with OpenTelemetry and Tempo.
- HTTP, TCP and ICMP endpoint availability checks.
- Prometheus alert rules and Telegram notifications.
- Preconfigured Grafana dashboards and datasources.
- Persistent storage for monitoring data.
- Docker health checks and automatic container restarts.
- Configurable Prometheus service discovery.
- Multiple deployment modes.
- Automatic HTTPS through Caddy and Let's Encrypt.

## Grafana Dashboards

Dashboards are provisioned automatically when Grafana starts.

Dashboard | Description
| -- | -- |
Node Exporter — Clean Overview | CPU, memory, disk, network, uptime and system load
Docker Container Monitoring | Container CPU, memory and network usage
Monitoring Stack Health | Health and performance of monitoring components

Dashboard configuration files:

```text
grafana/
└── provisioning/
    ├── dashboards/
    │   ├── dashboard.yml
    │   ├── docker-monitoring.json
    │   ├── monitoring-stack-health.json
    │   └── node-exporter-clean.json
    └── datasources/
        └── datasource.yml
```

### Project Structure

```text
.
├── alertmanager/
│   └── alertmanager.yml
├── blackbox/
│   └── blackbox.yml
├── caddy/
│   └── Caddyfile
├── fluent-bit/
│   ├── fluent-bit.conf
│   └── parsers.conf
├── grafana/
│   └── provisioning/
│       ├── dashboards/
│       └── datasources/
├── loki/
│   └── loki-config.yml
├── node-exporter/
├── otel/
│   └── config.yaml
├── prometheus/
│   ├── prometheus.yml
│   ├── rules.yml
│   └── targets/
├── tempo/
│   └── tempo.yaml
├── secrets/
├── docker-compose.yml
├── docker-compose.ip.yml
├── docker-compose.kvm.yml
├── daemon.json
└── .env.example
```

## Requirements

- Linux server or virtual machine.
- Docker Engine.
- Docker Compose v2.
- Sufficient disk space for persistent monitoring data.
- Network access to monitored endpoints.

For domain deployment:

- A registered domain.
- DNS A/AAAA records pointing to the server.
- Ports 80 and 443 accessible from the internet.

## Installation

### 1. Clone the repository
```bash
git clone https://github.com/eugenechernereus/monitoring_stack_docker
cd monitoring_stack_docker
```

### 2. Configure environment variables
```bash
cp .env.example .env
```

Edit .env and configure at least:

```env
TZ=UTC

GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=CHANGE_ME

GRAFANA_PORT=3000
GRAFANA_ROOT_URL=http://localhost:3000/
```

Use a strong Grafana administrator password.

### 3. Configure Docker Engine metrics

Copy the Docker daemon configuration:

```bash
sudo cp daemon.json /etc/docker/daemon.json
```

Restart Docker:

```bash
sudo systemctl restart docker
```

Verify the metrics endpoint:

```bash
curl http://localhost:9323/metrics
```

**Security:** Restrict access to port 9323 using firewall rules. Docker Engine metrics should not be exposed to untrusted networks.

### 4. Configure Telegram notifications

Create a bot using @BotFather.

Store the bot token in:

```text
secrets/tg_token
```

Set the appropriate Telegram chat_id in:

```text
alertmanager/alertmanager.yml
```

Never commit credentials or secrets to Git.

### Access rights

```
sudo chown -R 10001:10001 tempo/data
sudo chown -R 65534:65534 prometheus/data
sudo chown -R 472:472 grafana/data
sudo chown -R 10001:10001 loki/data
sudo chown -R 65534:65534 alertmanager/data
sudo chown 65534:65534 secrets/tg_token
sudo chmod 700 secrets
sudo chmod 600 secrets/tg_token
```

***
## Deployment Modes

The project supports three deployment modes.

### IP Mode

Direct access to Grafana through localhost.

Configure:

```env
GRAFANA_ROOT_URL=http://localhost:3000/
GRAFANA_BIND_IP=127.0.0.1
GRAFANA_PORT=3000
```

Start:

```bash
docker compose \
  -f docker-compose.yml \
  -f docker-compose.ip.yml \
  up -d
```

Access:

```text
http://localhost:3000
```

### KVM Mode

Access Grafana through the virtual machine's IP address.

Configure:

```env
GRAFANA_ROOT_URL=http://IP_VM:3000/
GRAFANA_BIND_IP=0.0.0.0
GRAFANA_PORT=3000
```

Start:

```bash
docker compose \
  -f docker-compose.yml \
  -f docker-compose.kvm.yml \
  up -d
```

Access:

```text
http://IP_VM:3000
```

Restrict access to port 3000 through firewall rules.

### Domain Mode (HTTPS)

Access Grafana through a custom domain using Caddy as a reverse proxy.

Configure:

```env
DOMAIN=grafana.example.com
ACME_EMAIL=admin@example.com

GRAFANA_ROOT_URL=https://grafana.example.com/
GRAFANA_BIND_IP=127.0.0.1
```

Start:

```bash
docker compose config
docker compose --profile proxy up -d
```

Access:

```text
https://grafana.example.com
```

Caddy automatically obtains and renews TLS certificates through Let's Encrypt.

Ensure that DNS records point to your server and ports 80 and 443 are accessible.

### Deployment Comparison

Mode | Access | HTTPS
| -- | -- | -- |
IP | localhost / server IP | No
KVM | VM IP address | No
Domain | Custom domain | Yes, automatic

Use only one deployment mode at a time.

***
## Monitoring Configuration

### Prometheus

Prometheus configuration:

```text
prometheus/prometheus.yml
```

Alert rules:

```text
prometheus/rules.yml
```

Additional monitoring targets can be registered through file-based service discovery:

```text
prometheus/targets/
```

Example:

```yaml
- targets:
    - 192.168.1.100:9100
  labels:
    instance: server-01
    environment: production
    role: application
```

### Log Collection

Fluent Bit collects:

- Docker container logs.
- Linux system logs.
- Authentication logs where available.

Logs are forwarded to Loki and can be explored through Grafana.

### Distributed Tracing

Applications can send traces to the OpenTelemetry Collector using OTLP:

Protocol | Endpoint
| -- | -- |
gRPC | localhost:4317
HTTP | localhost:4318

The Collector processes incoming traces and exports them to Tempo.

The OTLP endpoints should remain restricted to trusted application networks.

If you plan to send telemetry data from applications running directly on Ubuntu Server, add in docker-compose.yml:

```
  otel:
    ports:
      - "127.0.0.1:4317:4317"
      - "127.0.0.1:4318:4318"
```

For remote applications, a separate configuration of availability and firewall settings will be required.

### Blackbox Monitoring

Blackbox Exporter supports:

- HTTP availability checks.
- TCP connectivity checks.
- ICMP connectivity checks.

Targets and probe modules are configured in:

```text
blackbox/blackbox.yml
prometheus/prometheus.yml
```

***
## Useful Commands

Check service status:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs -f
```

View a specific service:

```bash
docker compose logs -f prometheus
```

Validate configuration:

```bash
docker compose config
```

Restart the stack:

```bash
docker compose restart
```

Stop the stack:

```bash
docker compose down
```

***
## Data Persistence

Monitoring data is stored in local directories:

Component | Storage
|-- | -- |
Prometheus | prometheus/data/
Grafana | grafana/data/
Loki | loki/data/
Tempo | tempo/data/
Alertmanager | alertmanager/data/
Fluent Bit | fluent-bit/state/

These directories are excluded from Git.

Regular backups are recommended, especially for Grafana configuration and monitoring history.

***
## Security Considerations

- Never commit .env or secret files.
- Use strong Grafana administrator credentials.
- Restrict access to Prometheus and internal service endpoints.
- Protect Docker Engine metrics with firewall rules.
- Keep the Docker images and host operating system updated.
- Use HTTPS for public access.
- Avoid exposing internal monitoring services directly to the internet.
- Back up persistent monitoring data regularly.

