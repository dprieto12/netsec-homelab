# IP Plan

## Address Spaces
* Home LAN:
    * 192.168.1.0/24
    * Owned by Home Router
    * **Note:** DHCP Pool Range Unknown
* Lab Address Space: (Planned)
    * 10.10.0.0/16 divided into one /24 per VLAN (see `Planned Lab VLANs`)
    * Owned by Pi Router

## Allocation Table
### Current:
| **Device** | **Role** | **Address** | **Method** | **Notes** |
| --- | --- | --- | --- | --- |
| Home Router | Home Gateway | 192.168.1.1 | Static | Not managed by me |
| Proxmox Host (`pve`) | Hypervisor | 192.168.1.22 | Static + Reserved | [See Decision 0003](../decisions/0003-static-ip-and-reservation.md) |
| Ubuntu Server (`lab-test-01`) | Lab VM | 192.168.1.47 (Not Guaranteed) | DHCP |  |

### Planned:
| **Device** | **Role** | **Address** | **Method** | **Notes** |
| --- | --- | --- | --- | --- |
| Pi Router (WAN) | Uplink | 192.168.1.x | Static + Reserved | WAN port faces `Home LAN` |
| Pi Router (LAN) | Lab Gateway | 10.10.(VLAN ID).1/24 | Static | Managed by me; see `Planned Lab VLANs` for IDs |
| Managed Switch | VLAN Management | 10.10.10.2 | Static | When purchased, check to see if/how it manages itself | 
| Proxmox Host (`pve`) | Hypervisor | 10.10.10.10 | Static | On `Management VLAN` |
| Ubuntu Server (`lab-test-01`) | Lab VM | 10.10.30.x | DHCP | On `Sandbox VLAN`, needs to be renamed to `sbx-ubuntu-server-01` |
| Backup Server Node | Physical Node | 10.10.20.10 | Static | On `Services VLAN` |
| AD Server | Lab VM | 10.10.40.10 | Static | On `AD VLAN` |

## Planned Lab VLANs
**VLAN Rule:** Third Octet of IP = VLAN ID

| **VLAN** | **Zone** | **Subnet** | **Status** |
| --- | --- | --- | --- |
10 | Management | 10.10.10.0/24 | Planned |
20 | Services | 10.10.20.0/24 | Planned |
30 | Sandbox | 10.10.30.0/24 | Planned |
40 | AD | 10.10.40.0/24 | Planned |

## IP Ranges
| **IP Suffix** | **Assigned To** |
| --- | --- |
| .0 | Network ID |
| .1 | Gateway |
| .2 to .9 | Network Gear |
| .10 to .49 | Static Servers |
| .50 to .199 | DHCP |
| .200 to .254 | Spare |
| .255 | Broadcast Address |

## Naming and IDs
| **VM ID Range** | **VM Purpose** |
| --- | --- |
| 9000+ | Templates (tmpl) |
| 100-199 | Infrastructure / Management (infra/mgmt) |
| 200-299 | Services (svcs) |
| 300-399 | Sandbox (sbx) |
| 400-499 | AD (ad) |

* **Hostname Pattern:** Use the convention `(zone)-(role)-(##)` 
    * Exception: Hypervisor uses the hostname `pve` even though it is on the `Management VLAN`
* **Admin Name:** Unless otherwise needed, use placeholder name `labops`

## Rules and Caveats
* **All significant changes MUST be documented here**
    * This log should be clean, concise, and updated with any change in order to ensure that the network is mapped accurately
    * Same goes for the network's [mermaid diagram](diagram.md)
* Static, reserved, and common IP addresses (see below) must be recorded here
    * Commonly assigned IPs should be noted (like with lab-test-01 on 192.168.1.47), where the machine typically gets the IP but does not have it set as static neither is the IP reserved for the device
    * If a device's IP is dynamic and changes often, using .x is acceptable
* Every static address on the `Home LAN` must also be reserved on the `Home Router`, because the pool range is unknown
    * This is primarily to be noted when arranging how the `Pi Router` will sit on the `Home LAN`
* IPv6 Policy (for now):
    * No router advertisements and no IPv6 forwarding
    * Firewall: uses dual-stack table and enforces drop on forward
    * Pi's WAN can still receive an IPv6 for its own use, lab hosts only get link-local addresses (fe80::)
    * Currently (Pre Phase 2): VMs on vmbr0 get public IPv6, which ends in Phase 2 once they're behind the Pi 



## Changelog
| **Date** | **Summary** |
| --- | --- |
| 2026-12-24 | Drafted initial IP plan covering completed and planned network architecture and naming schemes. | 