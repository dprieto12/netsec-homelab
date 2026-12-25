# Backups
Last Tested: 12/21/26

## Creating Backups
Backups are independent copies of VMs that allow for stronger long-term retention / protection compared to snapshots. In order to store a backup, you'll first need a place to save them (backup-hdd), which is laid out in [Phase 1's Summary](../projects/01-proxmox-foundation.md).
1. Find the VM you want to backup > ```Backup``` > ```Backup Now```
2. Choose your storage location (backup-hdd), mode Snapshot, compression ZSTD
3. Watch the logs until they state "Backup finished successfully"
4. Navigate to the storage ```Backups``` tab to ensure that a backup file has been saved

## Restoring Backups
Restoring a backup allows a new VM to be created from a saved backup. If a VM is destroyed and restored from a backup of it, it should use the same VM ID and not be Unique. If instead a VM is restored **alongside** the original, ensure that ```Unique``` is ticked so that the copy gets a new MAC address and give the VM a distinct ID.
1. Under your node, navigate to your storage (backup-hdd) > ```Backups```> select the backup > ```Restore```
2. Choose a VM ID and designate if the VM should be ```Unique```
3. Start up the new VM and log in to ensure that it runs healthy, has the correct hostname, and comes up on the network

## Retention Policy and Schedule
Enforcing a retention policy and schedule in Proxmox allows for creation and management of backups to be automated, ensuring that backups for selected VMs are made consistently while still maintaining other policy guidelines.
1. Navigate to ```Datacenter``` > ```Backup``` > ```Add a job```
2. Select your VMs, storage location (backup-hdd), a schedule for when backups are made, and a retention rule
    * Ex: For the backup setup on 12/21/26, the polcy and schedule goes as follows:
        - tmpl-ubuntu-lts and lab-test-01 are backed up
        - Stored on backup-hdd
        - Backups are made every Sunday at 10:00 AM
        - Keep-last 3 to ensure multiple are available without taking too much storage

## Copying Off the Box
Leaving backups solely on the PVE box leaves a vulnerability, though: If the entire box goes down, the backups stored on the box are lost too. Unless SMB or a different form of cross-device filesharing is set up, backing up these files is as simple as copying their files over SSH with an established client.
1. Create a local folder on your client where the backups will be stored, and note the directory
2. SSH into the host (main node, not child VMs) and note the directory that stores the backup files
    * In the case of the current PVE setup, they are in ```/mnt/pve/backup-hdd/dump```
3. From the terminal on your client, run a variation of ```scp```, like the following:
    ```bash
    scp -r /path/to/local/folder username@remote_host:/path/to/remote/destination/ # Copies the contents of the backup directory to your local directory
    ```
    * **Note:** ```rsync``` may be better for recurring copying to the same directory, since it will avoid duplicates. In my current usage, I create a new folder for every set of backups, so this has not been an issue yet.

## _Related: Backup [Log](../journal/12-21-26.md) and [Config](../../configs/backup-hdd.md)


