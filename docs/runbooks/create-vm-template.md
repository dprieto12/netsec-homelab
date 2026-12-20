# Creating a VM Template in Proxmox
This runbook covers the standard procedure for creating a VM template that can be used to create clone VMs. This is based off of my procedure in creating tmpl-ubuntu-lts (9000), so instructions / defaults may unintentionally favor that OS's procedures and not others.

## From Your Client (Browser & Web UI)
1. Get the ISO (as a file or link), then go to your node > ```local``` storage > ```ISO Images``` > ```Upload / Download from URL``` and add the verification checksum if desired
2. Create VM Wizard
    * **General:** ID "9xxx" and name "tmpl-(os name)-(specification)"
    * **System:** Tick "QEMU Agent" and set SCSI controller VirtIO SCSI single (unless other settings ideal)
    * **Disk:** VirtIO/SCSI, set storage (~25GB), "Discard" and "SSD emulation" (unless other settings ideal)
    * **CPU/Memory:** Set cores (~2), type host, and set RAM allocation (~2048MB)
    * **Network:** vmbr0, VirtIO (may change with later network changes)

## Within the VM Interface (Terminal or GUI)
3. Go through with installation defaults, create a user ("labops" is the default for most standard lab VMs), name the system "tmpl-(os name)", and if possible here install OpenSSH. When prompted to reboot, detach the ISO in ```Hardware``` > ```CD/DVD``` > ```Do not use any media``` and fully reboot the VM
4. On reboot, run the following (and any other necessary packages for the template):
    ```bash
    sudo apt update && sudo apt full-upgrade -y
    sudo apt install -y qemu-guest-agent
    sudo systemctl enable --now qemu-guest-agent
    ```
    * Ensure the VM's summary page now shows its IP, and after doing so add any client SSH keys to the system
5. To clean for cloning, run the following:
    ```bash
    sudo cloud-init clean --logs
    sudo truncate -s 0 /etc/machine-id
    sudo rm -f /etc/ssh/ssh_host_*
    sudo apt clean
    sudo shutdown -h now
    ```
    * Do not reboot the VM after. If you did on accident, rerun these commands

## Back in the Web UI
6. Right-click the VM > ```Convert to Template```

**Now, you have successfully created a VM Template! For instructions on cloning from a template, refer to [this runbook](clone-from-template.md)**.