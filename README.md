# Air-Gapped RHEL 8 Universal RPM Pull-Through Cache on Huawei Cloud

![RHEL 8](https://img.shields.io/badge/OS-RHEL%208.10-EE0000?style=flat-square&logo=redhat&logoColor=white)
![Nginx](https://img.shields.io/badge/Proxy-Nginx%201.30.8-009639?style=flat-square&logo=nginx&logoColor=white)
![Docker](https://img.shields.io/badge/Runtime-Docker%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![Cloud](https://img.shields.io/badge/Cloud-Huawei%20Cloud-FF0000?style=flat-square)

An enterprise-grade, containerized **Nginx Pull-Through Cache** architecture designed to serve OS patches, security updates (e.g., Kernel CVE remediation), and third-party packages to **air-gapped RHEL 8 servers** across **UAT, Staging, and Production** environments on **Huawei Cloud**.

Instead of maintaining storage-heavy full repository mirrors via `reposync`, this solution fetches RPMs on demand via an internet-connected **Middleman server**, handles **mutual TLS (mTLS)** authentication to Red Hat CDN, and hosts internal GPG keys for isolated workloads.

---

## Architecture Overview

```text
[ Red Hat CDN (mTLS) ]   [ EPEL / Remi / Docker / NodeSource / Grafana / etc. ]
          │                                         │
          └────────────────────┬────────────────────┘
                               ▼ (Outbound HTTPS / TCP 443)
┌─────────────────────────────────────────────────────────────────────────┐
│  Middleman Utility Server (RHEL 8 - Internet Connected)                 │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  Docker Container: nginx-middleman (network_mode: host)           │  │
│  │  • Handles mTLS upstream auth to cdn.redhat.com                   │  │
│  │  • Pull-through disk cache (/opt/repo-cache/nginx-cache)          │  │
│  │  • Serves local GPG keys (/gpg-keys/) with autoindex              │  │
│  └───────────────────────────────────────────────────────────────────┘  │
└───────────────┬──────────────────────┬──────────────────────┬───────────┘
                │ (Internal VPC / HTTP TCP 80 - Restricted)   │
                ▼                      ▼                      ▼
       [ UAT Workloads ]     [ Staging Workloads ]   [ Prod Workloads ]
         (Air-Gapped)            (Air-Gapped)           (Air-Gapped)
```

### Key Architectural Highlights
* **Zero-Storage-Waste Caching:** Uses Nginx `proxy_cache` (`keys_zone=rpm_cache:100m`, `max_size=50g`, `inactive=90d`) to cache only requested packages, saving >80% disk space compared to `reposync`.
* **Upstream mTLS Offloading:** Isolated client servers do not require individual Red Hat subscriptions or outbound internet access. Nginx authenticates upstream against `cdn.redhat.com` using bind-mounted entitlement certificates (`entitlement.pem` / `entitlement.key`).
* **Centralized GPG Key Distribution:** Hosts verified vendor GPG keys locally under `/gpg-keys/` so air-gapped clients can enforce `gpgcheck=1` without reaching external keyservers.
* **Multi-Repository Support (16 Upstreams):** Unified internal endpoints for RHEL BaseOS, AppStream, CodeReady Builder, EPEL, Remi (Safe & Modular), Docker CE, Grafana Enterprise, Nginx Stable, NodeSource (Node.js 22 & N|Solid), GetPageSpeed, Mono, Google Chrome, and CodeIT.
* **Containerized & Portable:** Deployed via Docker Compose using `network_mode: host` for native VPC network throughput and simplified firewall/ACL integration.

---

## Repository Structure

```text
.
├── README.md
├── docs/
│   └── network-security-huawei-cloud.md   # Huawei Cloud Security Group & NACL matrix
├── middleman/
│   ├── docker-compose.yaml                # Nginx container deployment manifest
│   └── nginx/
│       ├── nginx.conf                     # Global HTTP & proxy_cache_path definitions
│       └── conf.d/
│           └── repo.conf                  # Upstream proxy & mTLS location blocks
└── client/
    └── yum.repos.d/
        └── internal-cache.repo            # Drop-in DNF/YUM repo config for air-gapped nodes
```

---

## Network & Security Design (Huawei Cloud)

To maintain strict zero-trust isolation for non-internet workloads, traffic is governed at two layers on Huawei Cloud:

1. **Security Groups (Instance-Level Stateful Inspection):**
   * **Middleman SG:** Inbound `TCP 80` restricted strictly to whitelisted private IPs of UAT, Staging, and Production instances. Outbound `TCP 443` allowed to upstream CDN/mirror endpoints.
   * **Target Workloads SG (UAT / STG / PROD):** Zero public internet egress (`0.0.0.0/0` denied). Outbound `TCP 80` permitted exclusively to the Middleman private IP.
2. **Network ACLs (Subnet-Level Stateless Guardrails):**
   * Enforces subnet-level boundary policies between the management/middleman subnet and isolated application subnets, preventing unauthorized lateral movement.

*(See [`docs/network-security-huawei-cloud.md`](docs/network-security-huawei-cloud.md) for the complete rule matrix.)*

---

## Deployment Guide

### 1. Prepare Host Directories & Certificates (Middleman)
Create persistent directories for Nginx configurations, cache storage, logs, GPG keys, and Red Hat entitlement certificates:

```bash
mkdir -p /opt/docker/config/nginx/{conf.d,SSL}
mkdir -p /opt/repo-cache/{nginx-cache,gpg-keys}
mkdir -p /opt/logs/nginx

# Copy host Red Hat entitlement certificates for upstream mTLS
cp /etc/pki/entitlement/<cert-id>.pem /opt/docker/config/nginx/SSL/entitlement.pem
cp /etc/pki/entitlement/<cert-id>-key.pem /opt/docker/config/nginx/SSL/entitlement.key
cp /etc/rhsm/ca/redhat-uep.pem /opt/docker/config/nginx/SSL/redhat-ca.pem

# Populate local GPG keys for air-gapped clients
cp /etc/pki/rpm-gpg/RPM-GPG-KEY-* /opt/repo-cache/gpg-keys/
```

### 2. Deploy Nginx Proxy Container (Middleman)
Place `nginx.conf`, `conf.d/repo.conf`, and `docker-compose.yaml` into `/opt/docker/`, then start the service:

```bash
cd /opt/docker
docker compose up -d
docker exec nginx-middleman nginx -t
```

### 3. Configure Air-Gapped Clients (UAT / Staging / Production)
Disable default external repositories and deploy the internal cache repository file:

```bash
# Backup existing external repo definitions
mkdir -p /etc/yum.repos.d/disabled
mv /etc/yum.repos.d/*.repo /etc/yum.repos.d/disabled/

# Deploy internal cache repo configuration
cp client/yum.repos.d/internal-cache.repo /etc/yum.repos.d/internal-cache.repo

# Refresh metadata and verify cache connectivity
dnf clean all
dnf repolist -v
```

### 4. Verification & Cache Inspection
Check the `X-Cache-Status` response header to confirm cache behavior (`MISS` on initial fetch, `HIT` on subsequent requests):

```bash
curl -I [http://repo.internal.example.com/rhel-baseos/repodata/repomd.xml](http://repo.internal.example.com/rhel-baseos/repodata/repomd.xml)
```

---

## Staged Patching Workflow

All OS and kernel updates follow a strict promotion pipeline using identical cached RPM artifacts:

```text
[ UAT Validation ] ──▶ [ Staging Verification ] ──▶ [ Production Rollout ]
   (Cache MISS/HIT)          (100% Cache HIT)           (100% Cache HIT)
```

1. **UAT:** Executes `dnf update` first, populating the Middleman cache and validating application compatibility.
2. **Staging:** Pulls the exact cached RPM versions from Middleman for pre-production verification.
3. **Production:** Executes controlled maintenance window patching directly from the verified local cache.
