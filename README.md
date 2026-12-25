# Self-Hosted Linux Homelab & Hybrid Reverse Proxy Infrastructure

A 24/7, low-power self-hosted server running on repurposed laptop hardware (Ubuntu Server 26.04.1 LTS), exposed securely to the public internet through a lightweight VPS ingress node over a WireGuard VPN tunnel and Nginx reverse proxy.

---

## Architecture Overview

```mermaid
flowchart LR
    U[Public Users] -->|HTTPS 443| VPS[Public VPS\nNginx + Let's Encrypt SSL/TLS]
    VPS <-->|WireGuard VPN\n10.0.0.1 ↔ 10.0.0.2| HS[Ubuntu Server Homelab\nIntel Core i3-3217U]
    
    subgraph Docker Compose Stack
        HS --> FE[Frontend :3000]
        HS --> BE[Backend API :8080]
        BE --> DB[(PostgreSQL / MySQL)]
        HS --> OPS[Pi-hole / Lazytainer / Minecraft]
    end

    HS --> SMB[Samba SMB\nLocal Network Storage]
```

### Traffic Flow
1. **Ingress & TLS Termination:** Public HTTPS requests hit the VPS, where **Nginx** terminates SSL/TLS using automated **Let's Encrypt** certificates.
2. **Private Tunnel:** Nginx proxies traffic across a point-to-point **WireGuard VPN** tunnel (`10.0.0.1` $\leftrightarrow$ `10.0.0.2`) directly to the local homelab node.
3. **Internal Routing:** Docker Compose containers (`frontend:3000`, `backend:8080`, databases, and internal utilities) receive requests without ever opening home router ports or exposing the residential IP.

---

## Why This Design?
* **No Router Port Forwarding / CGNAT Bypass:** Routing public traffic through a VPS + WireGuard tunnel keeps the home network closed off and works reliably behind ISP CGNAT.
* **Centralized SSL Management:** All TLS certificates live on the VPS edge node rather than scattered across individual containers.
* **Low Power & Always-On:** Repurposed laptop hardware tuned with `intel_cpufreq` (`powersave` governor, 800–1000 MHz target clocks) and kernel `consoleblank` screen-off settings keeps electricity usage minimal for 24/7 operation.
* **Automated Resource Saving:** `Lazytainer` automatically spins down the containerized Minecraft server when idle and wakes it on incoming traffic.

---

## Hardware & Environment
* **Homelab Node:** Repurposed laptop — Intel Core i3-3217U, Ubuntu Server 26.04.1 LTS (headless)
* **Power Tuning:** `intel_cpufreq` (`powersave`), screen blanking enabled
* **Edge Node:** Budget Linux VPS (WireGuard hub + Nginx reverse proxy)
* **Storage:** Secondary hard drive shared via **Samba (SMB)** on the local LAN

---

## Running Services

| Service | Purpose | Internal Exposure |
| :--- | :--- | :--- |
| **Frontend** | Web UI for self-hosted apps | `:3000` via WireGuard/Nginx |
| **Backend API** | REST APIs (FastAPI / Node.js / Spring) | `:8080` via WireGuard/Nginx |
| **PostgreSQL / MySQL** | Persistent relational databases | Docker internal network |
| **Pi-hole** | Network-wide DNS ad & tracker blocking | Local LAN |
| **Minecraft (`itzg/minecraft-server`)** | Java Edition game server | Managed by **Lazytainer** |
| **Samba (SMB)** | Local file & backup storage | Local LAN |

---

## Sanitized Configuration Examples

### 1. Nginx Reverse Proxy (VPS Edge Node)
```nginx
server {
    listen 443 ssl http2;
    server_name api.yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/[yourdomain.com/fullchain.pem](https://yourdomain.com/fullchain.pem);
    ssl_certificate_key /etc/letsencrypt/live/[yourdomain.com/privkey.pem](https://yourdomain.com/privkey.pem);

    location / {
        proxy_pass [http://10.0.0.2:8080](http://10.0.0.2:8080);
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 2. WireGuard Peer Layout
* **VPS (`wg0`):** `10.0.0.1/24` (listens on UDP `51820`)
* **Homelab (`wg0`):** `10.0.0.2/24` (connects outbound to VPS with `PersistentKeepalive = 25` to maintain the tunnel through NAT)

---

## Security Practices
* Residential IP and router ports remain completely closed to the public internet.
* No private keys, passwords, or `.env` files are committed to this repository.
* All public web traffic is encrypted end-to-end via TLS (HTTPS) on the edge and WireGuard between the VPS and homelab.
