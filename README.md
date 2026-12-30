# **Old Laptop HomeLab Documentation**

Documentation of upcycling an old laptop into an Ubuntu server for DevOps and CyberSecurity learning

## Hardware and Operating System
| Component | Specification | Notes |
| :--- | :--- | :--- |
| **Device** | Acer Aspire 4740 | Battery removed for 24/7 AC safety |
| **CPU** | Intel Core i3-330M | 2 Cores, 4 Threads |
| **RAM** | 3.2 GiB usable | DDR3 |
| **Storage** | 298 GB HDD | Managed via LVM |
| **OS** | Ubuntu Server | Kernel 7.0.0-56-generic |

## Network Topology
```mermaid
flowchart TD
    R["Main Router"] -->|LAN - AP Mode| AP["Room Access Point"]
    AP -->|LAN / DHCP Reservation| S["acerlaptop Server"]
    AP -->|LAN / Wi-Fi| C["Client Devices (Desktop PC & ThinkPad X13)"]
```
