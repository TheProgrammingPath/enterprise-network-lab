# Enterprise Network Lab: Cisco Packet Tracer

A hierarchical enterprise network built and configured from scratch in Cisco Packet Tracer, covering core CCNA switching, routing and security topics. The network connects three departments (Sales, IT, HR) through redundant Core, Distribution and Access layers, and was tested with an intruder scenario and a live link-failure (failover) test.

![Topology](screenshots/topology.png)

## Network Design

```
                 Router (2911)
                      |
        Core1 ====EtherChannel==== Core2
          |   \                 /   |
          |     \             /     |
          |       \         /       |
         Dist1      \     /       Dist2
             \        \ /          /
              \                   /
               Access1 (2960)
          Sales | IT | HR PCs
```

| Layer | Devices | Role |
|---|---|---|
| Routing | Router5 (Cisco 2911) | Inter-VLAN routing (router-on-a-stick), DHCP server |
| Core | Core1, Core2 (Cisco 2960) | VTP server/client, STP root bridges, LACP EtherChannel |
| Distribution | Dist1, Dist2 (Cisco 2960) | Redundant uplinks to both cores |
| Access | Access1 (Cisco 2960) | End-user ports, port security, PortFast, BPDU Guard |

## IP Addressing

| VLAN | Department | Subnet | Gateway | DHCP range |
|---|---|---|---|---|
| 10 | Sales | 192.168.10.0/24 | 192.168.10.1 | .11 – .254 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 | .11 – .254 |
| 30 | HR | 192.168.30.0/24 | 192.168.30.1 | .11 – .254 |

Addresses .1 – .10 in each subnet are excluded from DHCP and reserved for infrastructure.

## Technologies Implemented

**VLANs and VTP**
- Created VLAN 10 (Sales), VLAN 20 (IT) and VLAN 30 (HR)
- Core1 configured as VTP server (domain `ENTERPRISE`); all other switches as VTP clients, so VLANs are defined once and propagate automatically

**Inter-VLAN Routing**
- Router-on-a-stick using 802.1Q subinterfaces (`Gig0/0.10`, `.20`, `.30`)
- Verified cross-department traffic (TTL 127 confirms the routed path)

**DHCP**
- Router acts as DHCP server with a separate pool per department, handing out IP address, default gateway and DNS server

**Spanning Tree (Rapid PVST+)**
- Rapid PVST+ enabled on all switches
- Load-balanced root bridges: Core1 is primary root for VLANs 10 and 30, Core2 for VLAN 20 (each is secondary for the others)
- PortFast and BPDU Guard on all end-user ports

**EtherChannel**
- Two Core1 ⇄ Core2 links bundled into Port-channel 1 using LACP (`mode active`), trunking all VLANs

**Port Security**
- Access ports limited to 1 MAC address with sticky learning and `violation shutdown`
- All unused switch ports administratively shut down

## Testing and Verification

**1. Intruder test (port security)**
Unplugged a legitimate PC and connected an unknown device to its port. The switch detected the unrecognized MAC address and moved the port to err-disabled, blocking the device.

![Intruder blocked](screenshots/intruder-blocked.png)

**2. Failover test (redundancy)**
Ran a continuous ping between departments while deleting the Dist1 → Access1 link. Rapid STP rerouted traffic through Dist2 with zero packets lost; only a brief latency spike (3–7 ms) was visible during the switchover

![Failover ping](screenshots/failover-ping%20(1).png)

**3. Cross-department connectivity**
All three departments reach each other through the router with 0% packet loss after convergence.

Useful verification commands: `show vlan brief`, `show vtp status`, `show spanning-tree vlan <id>`, `show etherchannel summary`, `show port-security address`, `show cdp neighbors`, `show ip interface brief`.

## Problems I Hit and How I Fixed Them

- **Replacing a computer triggered port security.** After swapping in a new PC on a secured port, DHCP failed. Comparing MAC addresses (`show port-security address` vs. the PC's link-local IPv6 address) showed the switch was still locked to the old PC's MAC. I removed the old sticky MAC and reset the port, the same task an admin performs when hardware is replaced.
- **EtherChannel port mismatch.** My cabling didn't match the original plan, so I used `show cdp neighbors` to identify the exact ports connecting the cores (Core1 Fa0/1–2, Core2 Fa0/1 and Fa0/10) before bundling them, instead of guessing.
- **CLI mode errors.** Several commands failed with `% Invalid input` because I was in the wrong mode. I learned to read the prompt first: `>` user, `#` privileged (show/copy), `(config)#` configuration.
- **Router setup wizard.** Answering "yes" to the initial configuration dialog trapped the router in setup mode; restarting the device and answering "no" gave a clean CLI.
- **DNS lookup on typos.** Mistyped commands at `#` made the switch try to resolve them as hostnames. Added `no ip domain-lookup` to prevent the delay.

## Files

| File | Description |
|---|---|
| `enterprise-lab-final.pkt` | Complete network |
| `enterprise-lab-step1.pkt` – `step7.pkt` | Build checkpoints, from a single switch to the full redundant design |
| `configs/` | `show running-config` output from each device |

## Author

Mohamed Toure, B.S. Cybersecurity student, Temple University
