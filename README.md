# Self-Hosted VPN Infrastructure with Tailscale, Headscale, and Raspberry Pi

## Overview

This project implements a self-hosted, distributed VPN infrastructure designed to bypass CGNAT limitations and enable secure cross-network communication.

The system uses Headscale as a self-hosted control server, Raspberry Pi devices as exit nodes, and an OPNsense router with VLAN segmentation to manage internal traffic. A cloud-hosted Oracle VM acts as the central coordination layer.

This setup enables secure remote access, static routing, and seamless communication between isolated networks without relying on traditional port forwarding.

---

## Architecture
## Architecture Diagram

```mermaid
graph TD

    A[Client Devices<br/>Laptop / Phone] -->|Tailscale| B[Headscale Server<br/>Oracle Cloud VM]

    A -->|Secure Tunnel (WireGuard)| C[Raspberry Pi Exit Node 1]
    A -->|Secure Tunnel (WireGuard)| D[Raspberry Pi Exit Node 2]

    C --> E[OPNsense Router]
    D --> E

    E --> F[VLAN 10 - Main Network]
    E --> G[VLAN 20 - Isolated Network]

    C -->|Internet Access| H[Public Internet]
    D -->|Internet Access| H

    B -->|Auth & Coordination| C
    B -->|Auth & Coordination| D

### Components

* **Oracle Cloud VM**

  * Hosts Headscale (control plane)
  * Handles authentication and coordination

* **Raspberry Pi Nodes**

  * Configured as Tailscale exit nodes
  * Route outbound traffic

* **OPNsense Router**

  * Manages VLAN segmentation
  * Handles internal routing rules

* **Client Devices**

  * Connect via Tailscale
  * Route traffic securely through exit nodes

---

## Key Features

* Self-hosted VPN using Headscale (no reliance on Tailscale SaaS)
* CGNAT bypass without port forwarding
* Secure remote access via Raspberry Pi exit nodes
* VLAN-based network segmentation
* Static routing across isolated networks
* Scalable architecture for additional nodes

---

## Tech Stack

* Tailscale
* Headscale
* Raspberry Pi (Linux)
* OPNsense
* Oracle Cloud VM
* WireGuard (underlying protocol)

---

## System Design

The system separates the control plane and data plane:

1. Client authenticates with Headscale (Oracle VM)
2. Peer-to-peer tunnels established via WireGuard
3. Traffic routed through Raspberry Pi exit nodes when needed
4. OPNsense manages VLAN segmentation and routing
5. Devices communicate securely across networks without exposing ports

---

## Deployment Steps

1. Deploy Headscale on Oracle VM
2. Configure Tailscale clients to use Headscale
3. Set up Raspberry Pi as exit nodes
4. Configure OPNsense VLANs and routing rules
5. Authenticate clients and establish tunnels

---

## Future Improvements

* Add monitoring dashboard for traffic and node status
* Automate node provisioning
* Implement DNS-based service discovery
* Expand to multi-region deployment
