# HNG-STAGE1
# deploy.sh — Automated Deployment Bash Script

A production-grade Bash script that automates the complete 
deployment of a Dockerized application to a remote Linux 
server in one command.

---

## Prerequisites

- Linux or macOS machine
- SSH access to a remote Linux server
- Git installed locally
- SSH key configured for the remote server

---

## How to Use

### 1. Clone this repo
git clone https://github.com/Lucky059/YOUR_REPO.git
cd YOUR_REPO

### 2. Make the script executable
chmod +x deploy.sh

### 3. Run it
./deploy.sh

---

## What the Script Prompts For

| Parameter | Description |
|---|---|
| Git Repository URL | HTTPS URL of your repo |
| Personal Access Token | PAT for private repo access |
| Branch name | Defaults to main |
| SSH Username | Remote server username |
| Server IP | Remote server IP address |
| SSH Key Path | Path to your private SSH key |
| App Port | Internal container port |

---

## What It Does

1. Validates all input parameters
2. Clones repo with PAT auth — pulls latest if exists
3. Verifies Dockerfile or docker-compose.yml exists
4. Checks SSH connectivity before touching server
5. Installs Docker, Docker Compose, and Nginx if missing
6. Transfers project files via rsync
7. Stops old containers and deploys fresh ones
8. Generates Nginx reverse proxy config dynamically
9. Validates deployment with health check and curl test
10. Logs every action to deploy_YYYYMMDD.log

---

## Logging

Every run creates a timestamped log file:
deploy_20260510_143022.log

---

## Error Handling

- Script exits immediately on any failure (set -euo pipefail)
- trap catches unexpected exits and logs the exact line
- Meaningful exit codes per stage

---

## Idempotency

Safe to run multiple times. Old containers are stopped 
and replaced cleanly on every run. No duplicate Nginx 
configs or Docker networks.

