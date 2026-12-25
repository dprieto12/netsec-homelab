# SSH Hardening for PVE Host
These changes were put in place near the end of Phase 1 on 12/17 (link to log below) as SSH was configured, setting ideal permissions and requirements for users accessing the host via secure shell by editing the sshd_config file

## What Changes & What Stays
* **Disable Root Login:** 
    * Hardening involved adding a non-root user with sudo and Administrator permissions, so SSH should only involve non-root users
    * Any necessary changes or access to root can still be managed by signing into root through the Web UI
* **Turn off Password Authentication:**
    * Upon setting up SSH between the client and the host, the client already has to enter the host user password, with an extra password being necessary if they decide to lock their SSH key. For the sake of ease and still with hardened security, I disabled password auth for each connection since the case of this authorization being abused (if someone else uses my device) is highly unlikely in my current environment.
* **Keep:**
    * All other Debian / Proxmox defaults for the file should be kept the same

## To Do
* Within the PVE shell:
    ```bash
    > nano /etc/ssh/sshd_config      # If not running from root, "sudo" may be needed
    ```
* Locate **PermitRootLogin** and **PasswordAuthentication**, uncommenting the lines and setting both arguments as "no"
* Save and exit the file
* Still in the shell, run the following:
    ```bash
    > sshd -t
    > systemctl reload ssh
    ```
* Afterwards, from a client attempt to SSH in both the right and wrong ways:
    ```bash
    > ssh root@192.168.1.x    # SSH should be denied
    > ssh user@192.168.1.x    # If key is registered with the user, then you will be logged straight into the user within the shell
    ```

## _Related: [Journal Log](../journal/12-17-26.md) and [Config](../../configs/ssh-settings.md)_