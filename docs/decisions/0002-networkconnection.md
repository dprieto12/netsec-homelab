# Determining a Sufficient Network Connection Method (Ethernet Powerline Chosen)

* Problem: My homelab is to be hosted upstairs, but my router is downstairs. I do not have ethernet ports to bridge this link
* Objective: Find the most suitable way to connect my homelab to my router

* Initial Approach: Use a WiFi extender to extend the signal of my router, hooking my homelab into its ethernet port

* Issues & Changes Along the Way:
    * The extender creates a new network that repeats the signal of my original network, so it was not guaranteed that it would issue IPs and MACs in line with my router
        * Upon hooking into the homelab and testing both the host shell and an Ubuntu Server VM, it was discovered that although the IP issuing was proper and true to my router, all devices on the extender received the same MAC address as the extender and therefore could not be identified individually on the network (which is vital for an IP reservation)
    * Instead, an ethernet powerline was chosen to ensure that IP and MAC leasing stayed true as if the host and VMs were hooked directly into my router
        * The TP Link AV1000 ensured this and no bottlecaps on network speeds, allowing for IP and MAC leasing that now allows for an IP reservation
        * However, the signal strength is still weaker than ideal, which could be combatted later by running an ethernet cable downstairs

* Conclusion: Use a gigabit port ethernet powerline, and later on consider a direct connection