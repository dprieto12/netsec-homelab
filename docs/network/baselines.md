# iPerf3 Baselines

## Recordings
| **Date** | **Link** | **Client -> Server** | **Direction** | **Receiver Mbps** | **Log** | **Notes** |
| --- | --- | --- | --- | --- | --- | --- |
| 11-23-26 | TP Link AV1000 | Wired Desktop -> PVE Box | Client to Server | 64 | [Powerline Deployment Log](../journal/11-23-26.md) | ```iperf3 -c 192.168.1.22``` |
| 11-23-26 | TP Link AV1000 | Wired Desktop -> PVE Box | Server to Client | 45 | [Powerline Deployment Log](../journal/11-23-26.md) | ```iperf3 -c 192.168.1.22 -R``` |
| 11-21-26 | TP Link AV600 | Wired Desktop -> PVE Box | Client to Server | 47 | [Lease Test Log](../journal/11-21-26.md) | ```iperf3 -c 192.168.1.22``` |
| 11-21-26 | TP Link AV600 | Wired Desktop -> PVE Box | Server to Client | 32 | [Lease Test Log](../journal/11-21-26.md) | ```iperf3 -c 192.168.1.22 -R```  |

## Conclusions
* **Chosen Powerline:** Given that the AV1000 was necessary as a pass-through solution along with the fact that it created less noise and allowed better transmission (and also due to its gigabit compatibility), it was ultimately picked as the current solution for an ethernet powerline to bridge the connection from upstairs to downstairs.
    * **[Read the Decision Log Here](../decisions/0002-networkconnection.md)**
* **Later On:** Since the transfer is still relatively low (likely due to noise and the nature of the powerline), I plan on running an ethernet cable directly downstairs into my router. It will be important to run another iPerf3 test here, to see what the maximum transfer rate is from my router (which unfortunately, may still be low). 
