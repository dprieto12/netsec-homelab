# Choosing a Proxmox Version (v8.4 Chosen)

* Objective: Find a Proxmox VE version that worked on my hardware while still providing the best experience / performance

* Initial Approach: Install the newest version of Proxmox VE (9.2) on the system if possible

* Issues & Changes Along the Way:
    * Each time I tried to install 9.2, my installation would fail at the last minute, which the console continually pointed to I/O errors
        * Initially suspecting my SSD, power supply, RAM, or the ISO and USB themselves, I isolated each piece and still encountered the same I/O issues
        * The ISO was in tact, RAM settings and power supply were good, and the install even failed on an HDD with a different USB being used
        * Personally, I suspect a small edge case in my old hardware, since I was installing the newest version on an over 10-yr old motherboard and CPU along with DDR3 RAM
    * Trying to install the newest edition of the last version, 8.4, proved to be entirely successful on the first run
        * Even running an update and upgrade (not to 9.2 yet), did not produce the I/O error, so an upgrade to 9.2 may be possible along the way

* Conclusion: Proxmox VE 8.4 is to be used on the current hardware, with the possibility of an upgrade to 9.2 later on