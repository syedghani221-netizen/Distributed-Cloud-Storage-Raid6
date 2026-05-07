# Distributed Cloud Storage System with RAID 6
### Cloud Computing CS-4075
**Authors:** Syed Ghani

---

## ✅ Implementation Status — COMPLETE

| Component | Status |
|-----------|--------|
| 5-Node Ceph Cluster | ✅ Running |
| All 5 Monitors Active | ✅ Quorum established |
| 4 OSDs (osd.0–osd.3) | ✅ All UP |
| RAID 6 Erasure Pool | ✅ Created & verified |
| Read/Write Test | ✅ Passed |
| Prometheus | ✅ Running :9095 |
| Grafana | ✅ Running :3000 |
| Alertmanager | ✅ Running :9093 |
| Node Exporter | ✅ Running :9100 |
| Sensu Backend | ✅ Running :4000 |
| Sensu Agents | ✅ All 5 nodes connected — 100% responsive |

---

## Project Overview

A fully distributed cloud storage system built on **AWS EC2** using **Ceph** with **RAID 6 erasure coding**, monitored in real-time via **Sensu**, **Prometheus**, and **Grafana**.

The system tolerates up to **2 simultaneous node/disk failures** without any data loss.

---

## Infrastructure

| Node | Private IP | Public IP | Role |
|------|-----------|-----------|------|
| ceph-node1 | 172.31.68.254 | 54.166.95.68 | Monitor + Manager + Admin |
| ceph-node2 | 172.31.75.26 | 13.223.207.79 | OSD Storage Node |
| ceph-node3 | 172.31.73.61 | 3.234.242.173 | OSD Storage Node |
| ceph-node4 | 172.31.78.140 | 13.216.3.41 | OSD Storage Node |
| ceph-node5 | 172.31.70.121 | 35.170.77.173 | OSD Storage Node |

- **Cloud:** AWS EC2 (us-east-1)
- **OS:** Ubuntu Server 22.04 LTS
- **Instance Type:** t3.small (2 vCPU, 2 GB RAM)
- **Storage:** 20 GB root + 10 GB OSD disk per node
- **Ceph Release:** Reef (latest stable)
- **Container Runtime:** Podman 4.9.3

---

## Architecture

```
                    ┌──────────────────────────────┐
                    │         ceph-node1            │
                    │    172.31.68.254              │
                    │  -------------------------    │
                    │  Ceph Monitor + Manager       │
                    │  Grafana        :3000         │
                    │  Prometheus     :9095         │
                    │  Alertmanager   :9093         │
                    │  Node-exporter  :9100         │
                    │  Sensu Backend  :4000         │
                    └────────────┬─────────────────┘
                                 │ ceph orchestration
          ┌──────────┬───────────┼───────────┬──────────┐
          │          │           │           │          │
  ┌───────┴──┐ ┌─────┴────┐ ┌───┴──────┐ ┌──┴───────┐
  │ceph-node2│ │ceph-node3│ │ceph-node4│ │ceph-node5│
  │  OSD.0   │ │  OSD.1   │ │  OSD.2   │ │  OSD.3   │
  │/dev/nvme1│ │/dev/nvme1│ │/dev/nvme1│ │/dev/nvme1│
  │Sensu Agt │ │Sensu Agt │ │Sensu Agt │ │Sensu Agt │
  └──────────┘ └──────────┘ └──────────┘ └──────────┘

        └──────────── RAID 6 Erasure Pool ────────────┘
                  distributed-storage (k=2, m=2)
                    40 GiB total | 109 MiB used
                      33 PGs | 3 objects
```

---

## Live Cluster Status

```
cluster:
  id:     866c6fc6-4161-11f1-9e4f-0bfb7cdf08e8

services:
  mon: 5 daemons, quorum ceph-node1,ceph-node2,ceph-node5,
                         ceph-node3,ceph-node4 (age 70m)
  mgr: ceph-node1.ncmcz1(active), standbys: ceph-node2.bfqtpb
  osd: 4 osds: 4 up (since 66m), 4 in (since 66m)

data:
  pools:   2 pools, 33 pgs
  objects: 3 objects, 577 KiB
  usage:   109 MiB used, 40 GiB / 40 GiB avail
  pgs:     33 active+clean
```

---

## RAID 6 Configuration

```bash
sudo ceph osd erasure-code-profile set raid6-profile \
  k=2 \
  m=2 \
  plugin=jerasure \
  technique=reed_sol_van \
  crush-failure-domain=osd

sudo ceph osd pool create distributed-storage erasure raid6-profile
sudo ceph osd pool application enable distributed-storage rgw
```

**k=2** — 2 data chunks | **m=2** — 2 parity chunks (Reed-Solomon)
System survives any **2 simultaneous OSD failures** without data loss.

---

## OSD Tree

```
ID  CLASS  WEIGHT   TYPE NAME      STATUS  REWEIGHT
-1         0.03918  root default
-3         0.00980    host ceph-node2
 0   ssd   0.00980      osd.0        up    1.00000
-5         0.00980    host ceph-node3
 1   ssd   0.00980      osd.1        up    1.00000
-7         0.00980    host ceph-node4
 2   ssd   0.00980      osd.2        up    1.00000
-9         0.00980    host ceph-node5
 3   ssd   0.00980      osd.3        up    1.00000
```

---

## Read/Write Verification

```bash
$ echo "Cloud Computing Assignment 3 - RAID6 Distributed Storage" | \
    sudo rados -p distributed-storage put test-object -

$ sudo rados -p distributed-storage get test-object /tmp/verify.txt
$ cat /tmp/verify.txt

Cloud Computing Assignment 3 - RAID6 Distributed Storage
```

---

## Monitoring Stack

### Services Running

```
NAME           PORTS         RUNNING  AGE
alertmanager   :9093,9094    1/1      running
grafana        :3000         1/1      running
mgr                          2/2      running
mon                          5/5      running
node-exporter  :9100         3/5      running
osd                          4        running
prometheus     :9095         1/1      running
```

### Sensu — All 5 Agents Connected

```
ID          Class  OS     Last Seen
ceph-node1  agent  linux  2026-04-26 12:38:29 UTC
ceph-node2  agent  linux  2026-04-26 12:38:15 UTC
ceph-node3  agent  linux  2026-04-26 12:38:19 UTC
ceph-node4  agent  linux  2026-04-26 12:38:23 UTC
ceph-node5  agent  linux  2026-04-26 12:38:26 UTC

Total Entities: 6 | Agents: 5 | Responsive: 100%
```

---

## Configuration Files

### `/etc/ceph/ceph.conf`
```ini
[global]
    fsid = 866c6fc6-4161-11f1-9e4f-0bfb7cdf08e8
    mon_host = [v2:172.31.68.254:3300/0,v1:172.31.68.254:6789/0] [v2:172.31.75.26:3300/0,v1:172.31.75.26:6789/0] [v2:172.31.73.61:3300/0,v1:172.31.73.61:6789/0] [v2:172.31.78.140:3300/0,v1:172.31.78.140:6789/0] [v2:172.31.70.121:3300/0,v1:172.31.70.121:6789/0]
```

### `/etc/sensu/backend.yml`
```yaml
state-dir: "/var/lib/sensu/sensu-backend"
log-level: "info"
agent-host: "0.0.0.0"
api-host: "0.0.0.0"
dashboard-host: "0.0.0.0"
dashboard-port: 4000
```

### `/etc/sensu/agent.yml`
```yaml
backend-url:
  - "ws://172.31.68.254:8081"
name: "ceph-node1"
namespace: "default"
subscriptions:
  - "linux"
  - "storage-nodes"
```

---

## Setup Guide

### Step 1 — All Nodes: Base Setup
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget gnupg2 lvm2 chrony
sudo hostnamectl set-hostname ceph-nodeX
sudo nano /etc/hosts   # add all 5 private IPs
```

### Step 2 — Node 1: Bootstrap Ceph
```bash
curl --silent --remote-name --location \
  https://github.com/ceph/ceph/raw/reef/src/cephadm/cephadm.py
sudo cp cephadm.py /usr/local/bin/cephadm
sudo chmod +x /usr/local/bin/cephadm
sudo cephadm add-repo --release reef
sudo cephadm install ceph-common
sudo cephadm bootstrap \
  --mon-ip 172.31.68.254 \
  --initial-dashboard-user admin \
  --initial-dashboard-password Admin@12345 \
  --allow-overwrite --skip-monitoring-stack
```

### Step 3 — Add OSD Nodes
```bash
# On each OSD node
sudo su -
echo "CEPH-PUB-KEY" > /root/.ssh/authorized_keys
chmod 600 /root/.ssh/authorized_keys
sed -i 's/PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
systemctl restart sshd

# On Node 1
sudo ceph orch host add ceph-node2 172.31.75.26
sudo ceph orch host add ceph-node3 172.31.73.61
sudo ceph orch host add ceph-node4 172.31.78.140
sudo ceph orch host add ceph-node5 172.31.70.121
```

### Step 4 — Add OSD Disks
```bash
sudo ceph orch daemon add osd ceph-node2:/dev/nvme1n1
sudo ceph orch daemon add osd ceph-node3:/dev/nvme1n1
sudo ceph orch daemon add osd ceph-node4:/dev/nvme1n1
sudo ceph orch daemon add osd ceph-node5:/dev/nvme1n1
```

### Step 5 — RAID 6 Pool
```bash
sudo ceph osd erasure-code-profile set raid6-profile \
  k=2 m=2 plugin=jerasure technique=reed_sol_van crush-failure-domain=osd
sudo ceph osd pool create distributed-storage erasure raid6-profile
sudo ceph osd pool application enable distributed-storage rgw
```

### Step 6 — Monitoring Stack
```bash
sudo ceph mgr module enable prometheus
sudo ceph orch apply prometheus
sudo ceph orch apply grafana
sudo ceph orch apply alertmanager
sudo ceph orch apply node-exporter
```

### Step 7 — Sensu
```bash
curl -s https://packagecloud.io/install/repositories/sensu/stable/script.deb.sh | sudo bash
sudo apt-get install -y sensu-go-backend sensu-go-agent sensu-go-cli
sudo systemctl enable sensu-backend sensu-agent
sudo systemctl start sensu-backend sensu-agent
```

---

## Key Lessons Learned

- Ceph SSH authentication runs as **root** — key must be in `/root/.ssh/authorized_keys`
- `ceph` command requires `cephadm install ceph-common` after bootstrap
- AWS vCPU default limit is 5 — must request increase to 10 for 5x t3.small
- Podman works as container runtime — Docker not required
- cephadm deploys full monitoring stack in 4 commands

---

## Authors

| Name |
|------|
| Syed Ghani 

*Cloud Computing CS-4075  | April 2026*
