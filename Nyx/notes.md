# Nyx — Network & Remote Access Node

## Hardware & System
- **Model:** Intel NUC
- **CPU:** Intel Core i3-8109U
- **RAM:** 4 GB
- **OS:** Windows `[11 Pro]`
- **Local IP:** `192.168.0.36` (Static / DHCP Reservation)

---

## Tailscale Configuration
- **Role:** Exit Node
- **Unattended Mode:** Enabled *(Allows Tailscale to run before Windows user login)*
- **Subnet Router:** `[Enabled (192.168.0.0/24)]`
- **Key Expiry:** `[Disabled in Tailscale Admin Console]`

---

## Windows Reliability & Power Settings
- **Sleep / Hibernate:** Disabled (Set to `Never` on AC power)
- **BIOS Auto Power-On:** `[Enabled — After Power Failure: Power On]`
- **Remote Management:** `[RDP / Chrome Remote Desktop]`
- **Auto-Login:** `[Not needed due to Tailscale Unattended Mode]`

---

## Maintenance Notes
- **Purpose:** Dedicated low-power gateway for routing remote traffic through the home network via Tailscale.
- **Secrets Policy:** Tailscale auth keys and Tailnet IP addresses are intentionally excluded from this repository.
