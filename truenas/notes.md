# TrueNAS Storage Node

## Hardware & System
- **CPU:** Intel i7-3770k
- **Motherboard:** ASUS Z77 Sabertooth
- **RAM:** 24 GB
- **Local IP:** `192.168.0.214`
- **TrueNAS Version:** `25.04.2.6`

---

## ZFS Storage Pools
| Pool Name | Layout | Drives | Purpose |
| :--- | :--- | :--- | :--- |
| `Storage` | `1 x RAIDZ1` | `6x 6TB WD Red` | Main data, media, photos |
| `RuinousCore` | `1 x RAIDZ1` | `6x 4TB Mixed` | iSCSI |
| `Bootpool` | `Single SSD` | `1x 120GB SSD` | TrueNAS OS |

---

## Network Shares & Targets

### NFS Shares
| Dataset Path | Allowed Host | Mount Point on Client | Purpose |
| :--- | :--- | :--- | :--- |
| `/mnt/Storage/Storage/Media` | Dionysus (`192.168.0.232`) | `/home/dionysus/plex/media` | Plex media library |
| `/mnt/Storage/immich` | Hermes (`192.168.0.231`) | `/mnt/immich` | Immich photo library |

### iSCSI Targets
| Target Name | Extent / Zvol Size | Client PC | Purpose |
| :--- | :--- | :--- | :--- |
| `SavageApple` | `7TB` | PC 1 (`192.168.0.249`) | Block storage |
| `Oblivion` | `7TB` | PC 2 (`192.168.0.250`) | Block storage |

### SMB Shares
| Share Name | Dataset Path | Clients | Purpose |
| :--- | :--- | :--- | :--- |
| `[e.g., Media]` | `/mnt/Storage/Storage/Media` | SavageApple, Oblivion | Network file access |
| `[e.g., Documents]` | `/mnt/Storage/...` | SavageApple, Oblivion | Shared files & backups |

---

## Services Running on TrueNAS
- **Syncthing:** `http://192.168.0.214:8384`
  - **Andromeda Documents** — Standard sync (Send & Receive) for documents.
  - **Completed** — Receive Only folder pulling completed downloads from the seedbox.

---

## Backup & Recovery
- **Config Backup Location:** `Desk USB stick`
- **Last Exported:** `2026-11-28` *(Exported with Password Secret Seed checked — do NOT upload `.tar` or `.db` files to GitHub)*
