# Infrastructure

## Compute and storage

| Node | Compute | Storage | Workload fit |
|---|---|---|---|
| Primary laptop | Ubuntu, x86-64, 8 cores, 32 GB RAM, dedicated GPU | 1 TB internal NVMe and 4 TB USB HDD | Host applications and databases on the NVMe. Use the HDD for bulk data and the GPU for supported jobs. |
| Raspberry Pi | Raspberry Pi OS Lite, ARM64, 4 cores, 8 GB RAM | microSD boot drive and 1 TB USB SSD | Run lightweight services that should stay available during laptop maintenance, such as monitoring. The SSD can hold selected backups once verified. |

## Network and power

A gateway handles routing, DHCP, and Wi-Fi. Both nodes connect through a gigabit Ethernet switch. A UPS backs the gateway, switch, and both nodes.

## Operating constraints

- Confirm that packages and container images support the target architecture.
- Check live state before relying on the GPU or external drives. Confirm disk identity before storage changes.
- Get approval before exposing services, changing network settings, or making destructive storage changes.
