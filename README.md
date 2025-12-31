# 🛡️ Operation IRONCLAD: Defense-Grade IoT Platform

> **Status:** ✅ Phase 1 Completed (Infrastructure Up)
> **Operator:** Lead DevSecOps
> **Tech Stack:** K3s, Raspberry Pi 5, STM32, FPGA, Cilium

### 🎯 Project Mission
**Operation IRONCLAD** is a proof-of-concept designed to demonstrate how **Cloud Native technologies** (Kubernetes) can be securely deployed at the tactical edge to control **Embedded Systems** (Microcontrollers & FPGAs).

**Key Capabilities:**
* 🛡️ **Hardened Infrastructure:** Air-gapped capable networking with Static IPs and VLAN segmentation.
* ⚡ **High-Performance Compute:** Utilizing Raspberry Pi 5 (16GB) for AI inference and data aggregation.
* 🕹️ **Hardware-in-the-Loop:** Direct orchestration of STM32 peripherals via Kubernetes Custom Resources.

---

## 🗺️ Physical Infrastructure Topology

This diagram represents the hard-wired connections and Static IP allocation of the cluster.

```mermaid
graph TD
    %% Nodes
    ISP((Internet / ISP))
    Router[Box Internet<br/>192.168.1.1]
    Switch[Switch TP-Link<br/>Unmanaged]

    subgraph "Cluster IRONCLAD"
        Master[<b>Command Center</b><br/>RPi 5 - 16GB<br/>192.168.1.24]
        Worker1[<b>Compute Node</b><br/>RPi 5 - 8GB<br/>192.168.1.23]
        Worker2[<b>Secure Gateway</b><br/>RPi 4<br/>192.168.1.22]
    end

    subgraph "Peripherals"
        STM32[STM32 Microcontroller<br/>USB Link]
    end

    %% Connections
    ISP === Router
    Router === Switch
    Switch ===|Eth| Master
    Switch ===|Eth| Worker1
    Switch ===|Eth| Worker2
    Worker2 ---|USB Serial| STM32

    %% Styling
    style Master fill:#f96,stroke:#333,stroke-width:2px
    style STM32 fill:#9cf,stroke:#333,stroke-width:2px
```

## ☸️ Kubernetes Cluster Logical View

Current node labeling and role distribution strategies.

```mermaid
mindmap
  root((<b>K3s Cluster</b><br/>v1.33.6))
    Master(<b>command-center</b>)
      ::icon(fa fa-server)
      Control Plane
      Etcd Database
      API Server
    Worker1(<b>compute-node</b>)
      ::icon(fa fa-microchip)
      Label: high-cpu
      Role: AI Inference & CI/CD
    Worker2(<b>secure-gateway</b>)
      ::icon(fa fa-shield)
      Label: zone=edge
      Label: hardware=stm32
      Role: IoT Controller
```

---

## 🏗️ Deployment Log

**Date:** 2025-12-31
**Workflow:** Zero-Touch Provisioning & Cluster Bootstrap

### 1. Provisioning Workflow

```mermaid
sequenceDiagram
    participant Admin as Admin Laptop
    participant SD as SD Cards
    participant RPi as Raspberry Pis
    participant Net as Network (Switch)

    Note over Admin, SD: 1. OS Preparation (Headless)
    Admin->>SD: Flash Raspberry Pi OS Lite (64-bit)
    Admin->>SD: Config SSH + Hostname + User (ayoub)
    Admin->>SD: Disable Wi-Fi (Air-Gap Prep)

    Note over RPi, Net: 2. Physical Deployment
    SD->>RPi: Insert Cards
    Admin->>RPi: Power ON
    RPi->>Net: DHCP Request (First Boot)

    Note over Admin, RPi: 3. Network Lockdown
    Admin->>Net: Nmap Scan (Discovery)
    Net-->>Admin: IPs identified (.24, .23, .22)
    Admin->>RPi: SSH Key Cleansing (Security)
    Admin->>RPi: Force Static IP (nmcli)
    Admin->>RPi: Enable Cgroups (cmdline.txt)
    RPi->>RPi: Reboot & Apply Config

    Note over Admin, RPi: 4. Kubernetes Bootstrap
    Admin->>RPi(Master): Install K3s (No Traefik)
    RPi(Master)-->>Admin: Generate Node Token
    Admin->>RPi(Workers): Join Cluster with Token
    RPi(Workers)->>RPi(Master): TLS Handshake & Registration
```

### 2. Installation Runbook (Commands Used)

#### Phase A: Network & OS Hardening
*Objective: Standardize all nodes before clustering.*

**1. Enable Cgroups (Required for K3s on Debian Bookworm):**
```bash
sudo sed -i '$ s/$/ cgroup_enable=cpuset cgroup_enable=memory cgroup_memory=1/' /boot/firmware/cmdline.txt
sudo reboot
```

**2. Static IP Locking (Example for Master):**
```bash
sudo nmcli con mod "Wired connection 1" ipv4.addresses 192.168.1.24/24 ipv4.gateway 192.168.1.1 ipv4.dns "1.1.1.1,8.8.8.8" ipv4.method manual
sudo nmcli con up "Wired connection 1"
```

#### Phase B: Cluster Bootstrap
*Objective: Deploy K3s Master and join workers.*

**1. Master Node Initialization (`command-center`):**
*Disabling default ingress to prepare for Cilium/Custom Ingress later.*
```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC='server --disable traefik --disable servicelb --write-kubeconfig-mode 644' sh -
```

**2. Worker Nodes Enlistment:**
```bash
# Token retrieval from Master
sudo cat /var/lib/rancher/k3s/server/node-token

# Join Command (Executed on compute-node and secure-gateway)
curl -sfL https://get.k3s.io | K3S_URL=https://192.168.1.24:6443 K3S_TOKEN=<SECRET_TOKEN> sh -
```

#### Phase C: Role Assignment (Labeling)
*Objective: Define strategic roles for hardware isolation.*

```bash
# Assigning Worker Roles
kubectl label nodes compute-node node-role.kubernetes.io/worker=worker
kubectl label nodes secure-gateway node-role.kubernetes.io/worker=worker

# Tagging Hardware Capabilities
kubectl label nodes secure-gateway hardware=stm32 zone=edge
kubectl label nodes compute-node capability=high-cpu
```

### 3. Remote Ops Configuration (Admin Laptop)
**Objective:** Establish a secure Command & Control (C2) link from the Admin Workstation (ThinkPad).

Since the cluster uses an internal self-signed certificate, we must securely transfer credentials and configure the client to trust the private authority.

**1. Secure Credential Transfer:**
We use SSH piping to transfer the binary keys without corruption (copy-pasting text often breaks formatting).

```bash
# Create local config directory
mkdir -p ~/.kube

# 1. Download configuration atomically via SSH Pipe
ssh ayoub@192.168.1.24 "sudo cat /etc/rancher/k3s/k3s.yaml" > ~/.kube/config

# 2. Re-target API Endpoint (Localhost -> Master LAN IP)
sed -i 's/127.0.0.1/192.168.1.24/g' ~/.kube/config
```

**2. TLS Trust Configuration (Private Lab Mode):**
To manage the cluster without a public CA, we modify `~/.kube/config` to bypass strict TLS verification for the local IP.

* **Action:** Remove `certificate-authority-data` and replace with `insecure-skip-tls-verify: true`.

**Final `clusters` block structure:**
```yaml
clusters:
- cluster:
    insecure-skip-tls-verify: true
    server: https://192.168.1.24:6443
  name: default
```

**3. Validation:**
```bash
kubectl get nodes
# Output must show all nodes as "Ready"
```
