# Campus Network Redesign

A Cisco Packet Tracer simulation that combines two separate school networks into one organized, more reliable network.

- **Type:** Group academic project, November 2026
- **My role:** Topology rebuild and network configuration
- **Status:** Simulation only. This design was not installed at the school.

## Summary

| | |
| --- | --- |
| **Problem** | The school ran two separate networks and needed better segmentation, organized IP settings, and redundancy. |
| **Solution** | One campus network with four separate user groups, automatic IP addressing, and backup paths. |
| **Designed for** | 42 employees and 10 offices and facilities |
| **Equipment in the simulation** | 2 routers, 2 Layer 3 core switches, 5 access switches |

## Before and after

**Before:** Two separate networks. A sanitized topology screenshot will be added after review.

**After:** One campus network. The conceptual design below illustrates the proposed redundant core and access-layer layout.

```mermaid
flowchart TD
    ISP[Internet provider] --> R1[Router 1]
    ISP --> R2[Router 2]
    R1 --> C1[Core switch 1]
    R1 --> C2[Core switch 2]
    R2 --> C1
    R2 --> C2
    C1 <-->|EtherChannel| C2
    C1 --> A1[Offices and library]
    C2 --> A1
    C1 --> A2[Computer lab A]
    C2 --> A2
    C1 --> A3[Computer lab B]
    C2 --> A3
    C1 --> A4[Computer lab C]
    C2 --> A4
    C1 --> A5[Wireless access points]
    C2 --> A5
```

## What we built

| Problem or requirement | What we did | Why it helps |
| --- | --- | --- |
| Separate different users | Created 4 VLANs | Groups staff, guest, IT, and management devices |
| Organize IP settings | Planned the addresses and used DHCP | Devices get the correct settings automatically |
| Improve network availability | Added HSRP and redundant uplinks | A second core switch can take over as the gateway |
| Provide redundant links | Used EtherChannel and split the HSRP roles | Both core switches can carry traffic |
| Provide Internet access | Worked on routing and PAT | Gives the network a path to the Internet |
| Two separate networks | Joined them through a shared core | Gives IT one network to manage |

## VLAN and IP plan

These are private addresses used in the simulation.

| VLAN | Name | Used by | Network | Gateway |
| --- | --- | --- | --- | --- |
| 10 | STAFF | Offices and staff laptops | 192.168.10.0/24 | 192.168.10.254 |
| 20 | MGMT | Network equipment and cameras | 192.168.20.0/24 | 192.168.20.254 |
| 30 | GUEST | Labs, library, students, and guests | 192.168.30.0/24 | 192.168.30.254 |
| 99 | ICT | IT staff computers | 192.168.99.0/24 | 192.168.99.254 |

## Test results

| Test | How we checked | Result |
| --- | --- | --- |
| PC can reach its gateway | `ping` | Passed |
| HSRP active and standby roles | `show standby brief` | Passed |
| VLANs are on the correct ports | `show vlan brief` | To document |
| EtherChannel is active | `show etherchannel summary` | To document |
| Devices can reach the Internet server | `ping` and `show ip route` | To document |
| Network stays up when one uplink is removed | Disconnect one simulation uplink, then `ping` | To document |

Test screenshots are pending upload. Results marked Passed are from the lab notes; remaining results should be verified.

## My contribution

- Rebuilt and improved the network topology in Packet Tracer
- Configured VLANs, trunk ports, inter-VLAN routing, and DHCP
- Configured HSRP and helped set up EtherChannel
- Configured wireless LANs and access points
- Tested and troubleshot connectivity

The assessment, edge routing, and overall design were completed with my groupmates.

## What I would improve next

1. **Add ACLs** so guests cannot reach staff and management devices.
2. **Reserve the gateway addresses in DHCP** so .252 to .254 are never given to a client.
3. **Use a second Internet provider** so one provider outage does not disconnect the school.

## Project files

| Planned file or folder | Status |
| --- | --- |
| `campus-network-redesign.pkt` | Pending review for sensitive information |
| `configs/` | Sanitized router and switch configurations to add |
| `images/` | Sanitized topology screenshots to add |
| `verification/` | Verified test screenshots to add |

The school's name and identifying details have been removed. The equipment count and VLAN plan are based on the supplied project documentation.
