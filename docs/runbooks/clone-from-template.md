# Cloning from a VM Template in Proxmox
This runbook covers the standard procedures to created a linked clone of VM from a template and set it up as a distinct machine afterwards. If you have not created a template yet, please refer to [this runbook](create-vm-template.md).

## Clone & Setup
1. Right-click on your template > ```Clone``` > mode ```Linked Clone```, ID "xxx", and give it a name
2. Start it up and log in with the template credentials. Afterwards, perform the following:
    * Change hostname and password:
    ```bash
    sudo hostnamectl set-hostname (new-hostname)
    sudo nano /etc/hosts # Edit the hostname here, too
    sudo passwd # Create a new password for the user
    ```
    * Unless SSH already works, regenerate the SSH keys:
    ```bash
    sudo dpkg-reconfigure openssh-server
    sudo systemctl restart ssh
    ```
3. Using ```ip -br a``` and ```ip link```, confirm the IP and MAC addresses are different from the template

## Snapshots & Rollbacks
4. On the clone > ```Snapshots``` > ```Take Snapshot``` > name "clean-baseline" with ```RAM``` unticked
5. Inside the VM, break something or add/remove files
6. Test the snapshot by going to ```Snapshots``` > ```clean-baseline``` > ```Rollback``` and confirming the VM is back to normal