# Network Diagram

## Current State (After Phase 1):
```mermaid
flowchart TD
    Internet((Internet)) --- Router["Home Router<br/>192.168.1.1"]
    Router --- Home["Other Home Devices"]
    Router --- PLA["Powerline Adapter<br/>(downstairs)"]
    PLA -.- PLB["Powerline Adapter<br/>(upstairs)"]
    PLB --- Host["Proxmox Host<br/>192.168.1.22"]
    subgraph Box["Proxmox Box"]
        Host --- Bridge["vmbr0"]
        Bridge --- VMs["Lab VMs"]
    end
```

## Target State:
```mermaid
flowchart TD
    Internet((Internet)) --- Router

    Router --- PLA["Powerline Adapter <br/>(downstairs)"]
    PLA -.- PLB["Powerline Adapter<br/>(upstairs)"]
    PLB --- Pi["Pi Router<br/>10.10.VID.1<br/>(Planned)"]
    subgraph Lab["Lab Zone<br/>10.10.VID.0/24<br/>(Planned)"]
        Pi --- Switch["Managed Switch 10.10.10.2"]
        Switch --- Node["Backup Server Node 10.10.20.10<br/>(Planned)"]
        Switch --- PVE["pve <br/>10.10.10.10"]
        PVE --- VM["Sandbox VMs<br/>10.10.30.x"]
        PVE --- AD["ad-dc-01<br/>10.10.40.10<br/>(Planned)"]
        subgraph Box["Proxmox Box"]
            PVE
            VM
            AD
        end
    end
    Pi -. "Blocked" .- Other
    subgraph Home["Home LAN 192.168.1.0/24"]
        Router["Home Router<br/>192.168.1.1"]
        Other["Other Home Devices"]
        Router --- Other
    end
    classDef planned stroke-dasharray: 5 5
    class Pi,Switch,Node,AD, planned
```
