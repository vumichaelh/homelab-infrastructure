# homelab-infrastructure
Three-node homelab infrastructure featuring TrueNAS ZFS storage and headless Debian Docker nodes.

## Architecture Overview

```mermaid
graph TD
    subgraph Storage ["Storage Node (TrueNAS)"]
        NAS["i7-3770k | 24GB RAM<br/>ZFS Storage & Syncthing"]
    end

    subgraph Compute ["Compute Nodes (Debian Headless)"]
        DIONYSUS["Dionysus (Beelink i5-1035G1)<br/>Plex (Quick Sync), Dockge"]
        HERMES["Hermes (Beelink i5-8279U)<br/>Immich, Home Assistant, Pi-hole, CUPS, Dockge"]
    end

    subgraph Networking ["Networking / Remote Access"]
        NYX["NYX (Intel NUC i3-8109U)<br/>Windows | Tailscale Exit Node"]
    end

    subgraph Clients ["Workstations"]
        PC1["SavageApple"]
        PC2["Oblivion"]
    end

    NAS -- "NFS (Media)" --> DIONYSUS
    NAS -- "Storage Mount (Photos)" --> HERMES
    NAS -- "iSCSI Block Storage" --> PC1
    NAS -- "iSCSI Block Storage" --> PC2
```

---

## Hardware Overview

| Node | Hardware | OS | Local IP | Services |
| :--- | :--- | :--- | :--- | :--- |
| **TrueNAS** | i7-3770k / ASUS Z77 Sabertooth / 24GB RAM | TrueNAS | `192.168.0.214` | ZFS Storage, iSCSI, Syncthing, NFS |
| **Dionysus** (Media Node) | Beelink i5-1035G1 / 16GB RAM | Debian | `192.168.0.232` | Plex (Docker + Quick Sync), Dockge |
| **Hermes** (Utility Node) | Beelink i5-8279U / 16GB RAM | Debian | `192.168.0.231` | Immich, Home Assistant, Pi-hole, CUPS, Dockge |
| **NYX** (Network Node) | Intel NUC i3-8109U / 4GB RAM | Windows | `192.168.0.36` | Tailscale Exit Node |
| **SavageApple** (PC) | i9-10900k / ASUS Z590-E ROG STRIX / 64GB RAM | Windows | `192.168.0.249` | Gaming/Work Station |
| **Oblivion** (PC) | Ryzen 9 9900x / MSI X670E MAG Tomahawk / 32GB RAM | Windows | `192.168.0.250` | Gaming/Work Station |

---

## Services & Quick Links

| Service | Host Node | Local URL | Notes |
| :--- | :--- | :--- | :--- |
| **TrueNAS Web UI** | TrueNAS | `[http://192.168.0.214](http://192.168.0.214)` | ZFS pools, NFS shares, iSCSI targets |
| **Syncthing** | TrueNAS | `[http://192.168.0.214:8384](http://192.168.0.214:8384)` | Andromeda Documents & seedbox Completed sync |
| **Plex** | Dionysus | `[http://192.168.0.232:32400/web](http://192.168.0.232:32400/web)` | Hardware transcoding via `/dev/dri` |
| **Dockge (Media)** | Dionysus | `[http://192.168.0.232:5001](http://192.168.0.232:5001)` | Docker stack manager |
| **Immich** | Hermes | `[http://192.168.0.231:2283](http://192.168.0.231:2283)` | Photo backup & ML; library on TrueNAS |
| **Home Assistant** | Hermes | `[http://192.168.0.231:8123](http://192.168.0.231:8123)` | Smart home automation |
| **Pi-hole** | Hermes | `[http://192.168.0.231/admin](http://192.168.0.231/admin)` | Network-wide ad blocking & DNS |
| **CUPS** | Hermes | `[http://192.168.0.231:631](http://192.168.0.231:631)` | Network print server |
| **Dockge (Utility)** | Hermes | `[http://192.168.0.231:5001](http://192.168.0.231:5001)` | Docker stack manager |
| **Tailscale Exit Node** | NYX | `192.168.0.36` | Remote VPN exit node for home network traffic |

---

## Repository Structure

* **`Dionysus/`** — Docker Compose files for `plex` and `dockge`, plus `fstab.txt` for the TrueNAS NFS media mount.
* **`Hermes/`** — Docker Compose files for `immich`, `home-assistant`, `pihole`, and `dockge`, plus `fstab.txt` for the Immich storage mount.
* **`Truenas/notes.md`** — ZFS pool layout, drive inventory, NFS share paths, iSCSI targets, and config backup notes.

---

## Maintenance Notes
* **Media Mount:** TrueNAS NFS share mounted to `/mnt/media` on Dionysus.
* **Immich Storage:** Mounted via TrueNAS on Hermes.
* **Secrets Policy:** `.env` files, passwords, and TrueNAS `.tar`/`.db` config backups are intentionally excluded from this repository.

## Change Log
* **2026-11-28:** Initialized GitHub homelab documentation; separated Plex onto Dionysus (1035G1) and documented Hermes (8279U) and TrueNAS.
