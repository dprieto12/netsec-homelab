# Interfaces — vmbr0 Stanza
This is the stanza for vmbr0 in ```etc/network/interfaces```:

```bash
auto vmbr0
iface vmbr0 inet static
        address 192.168.1.22/24
        gateway 192.168.1.1
        bridge-ports enp2s0
        bridge-stp off
        bridge-fd 0
```

## _Related: IP Reservation [Log](../docs/journal/12-13-26.md) and [Runbook](../docs/runbooks/reserve-host-ip.md)_