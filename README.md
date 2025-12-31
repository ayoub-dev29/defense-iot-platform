# 🛡️ Operation IRONCLAD: Defense-Grade IoT Platform

> **Status:** ✅ Phase 2 Completed (Hardware Validation)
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

## ⚔️ Phase 2: Hardware-in-the-Loop Validation

**Objective:** Verify that a Kubernetes Pod can securely access physical hardware (STM32) connected to a specific worker node.

### 1. Hardware Passthrough Mechanism
We utilize **HostPath Volume Mounting** combined with **Node Affinity** to create a direct tunnel from the containerized environment to the physical USB interface.

```mermaid
graph LR
    subgraph "Worker Node: secure-gateway"
        direction TB
        USB[<b>Physical USB</b><br/>ST-Link V2.1]
        Kernel[<b>Linux Kernel</b><br/>/dev/ttyACM0]
        
        subgraph "K8s Pod: stm32-serial-check"
            Container[<b>Container</b><br/>Python Environment]
            Script[<b>Script</b><br/>pyserial scan]
        end
    end

    USB <-->|Hardware Interrupt| Kernel
    Kernel <-->|Volume Mount| Container
    Container <-->|Read/Write| Script

    %% Styling
    style USB fill:#f96,stroke:#333,stroke-width:2px
    style Script fill:#9cf,stroke:#333,stroke-width:2px
```

### 2. Validation Log
**Date:** 2026-01-01
**Test:** Serial Port Discovery via Container

1.  **Node Labeling:**
    `kubectl label nodes secure-gateway hardware=stm32`
2.  **Pod Scheduling:**
    The Pod was correctly scheduled on `secure-gateway` (Node Affinity match).
3.  **Execution Result:**
    ```bash
    root@stm32-serial-check:/# python -m serial.tools.list_ports
    /dev/ttyACM0 - ST-LINK/V2.1
    ```
    ✅ **SUCCESS:** The container successfully identified the physical microcontroller.

---

## 🏗️ Installation & Operations Log

### 1. Deployment Workflow (Phase 1)

```mermaid
sequenceDiagram
    participant Admin as Admin Laptop
    participant Master as Command Center
    participant Worker as Secure Gateway
    participant STM32 as STM32 Board

    Note over Admin, Master: Phase 1: Infrastructure
    Admin->>Master: Bootstrap K3s Cluster
    Master->>Worker: Join Cluster (Token Exchange)
    Admin->>Master: Configure Remote Access (kubectl)

    Note over Admin, STM32: Phase 2: Hardware Link
    Admin->>Worker: Apply Label (hardware=stm32)
    Admin->>Master: Deploy Hardware-Aware Pod
    Master->>Worker: Schedule Pod on Secure Gateway
    Worker->>STM32: Mount /dev/ttyACM0
    STM32-->>Admin: Serial Connection Established
```

### 2. Remote Ops Configuration (Admin Laptop)
**Objective:** Establish a secure Command & Control (C2) link from the Admin Workstation.

**1. Secure Credential Transfer:**
```bash
# Atomic config transfer via SSH Pipe
ssh ayoub@192.168.1.24 "sudo cat /etc/rancher/k3s/k3s.yaml" > ~/.kube/config
sed -i 's/127.0.0.1/192.168.1.24/g' ~/.kube/config
```

**2. TLS Trust Configuration:**
Modify `~/.kube/config` to bypass self-signed certificate errors in the private lab.
* Action: Replace `certificate-authority-data` with `insecure-skip-tls-verify: true`.

**3. Validation:**
```bash
kubectl get nodes
# Output must show all nodes as "Ready"
```
