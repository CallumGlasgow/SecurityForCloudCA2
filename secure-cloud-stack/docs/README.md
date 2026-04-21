# SecurityForCloudCA2

## Overview

This projects implements a secure private cloud hosting environment using Ubuntu server LTS and docker on VirtualBox. It shows layered security principles such as defence in depth, zero trust and least privilege access.

## Technologies
- Ubuntu Server LTS (VirutalBox vm)
- Docker + compose
- Traefik (Reverse Proxy and entrypoint management)
- Keycloak (identity and Access Management IAM)
- Grafana + Prometheus (Monitoring)
- Dozzle (logging)
- Trivy / ZAP (Vulnerability scans)

## Requirements
- Ubuntu
- VirtualBox VM

## Setup
### 1
Clone Repo
```sh
git clone https://github.com/CallumGlasgow/SecurityForCloudCA2.git
cd secure-cloud-stack/
```

### 2
Start services
```sh
docker compose up -d
docker compose ps
```

### 3 
Visit Services: 

https://logs.localhost/ 

https://traefik.localhost 

https://grafana.localhost/login

https://prometheus.localhost/query 

https://keycloak.localhost/admin/master/console/

### 
```sh
docker compose down
```

## Evidence
- Screenshots in evidence/screenshots/
- Sanitised logs in evidence/logs/
- Trivy scans in security/trivy/
- ZAP scans in security/zap/

##
PDF report in docs/

## Troubleshooting
First check status is UP for services.

If service links dont work try updaing local machine host file with

- 127.0.0.1 app.localhost
- 127.0.0.1 admin.localhost
- 127.0.0.1 keycloak.localhost
- 127.0.0.1 logs.localhost
- 127.0.0.1 grafana.localhost
- 127.0.0.1 prometheus.localhost
- 127.0.0.1 traefik.localhost


## AI Usage
Used ChatGPT assistance for error with Traefik version not working was version 3.0 -> 2.11 (tested v2.10 and 2.11 before keeping)

Used CoPilot to read over readME doc and report to ensure im meeting req. resulting in me nearlly forgetting to include Troubleshooting in readMe and Diagrams in report.

Used CoPilot for spelling mistakes. There was a lot.

Used CoPilot to troubleshoot no being able to render pages in browser. helped me add IPs to my laptop host file (shown in Troubleshooting section)