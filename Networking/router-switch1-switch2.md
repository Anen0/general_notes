# CCTV Network VLAN Configuration
## Switch Configuration Documentation

**Project:** Local Network Security / CCTV Network Segmentation  
**Date:** December 17, 2026  
**Primary VLAN:** VLAN 30 – CCTV-IoT  
**Network:** `192.168.30.0/24`

---

# 1. Network Hardware

The CCTV network uses two managed switches connected to an EdgeRouter.

| Hardware | Model | Role |
|---|---|---|
| Main Router | Ubiquiti EdgeRouter 6P | Routing, DHCP and VLAN gateway |
| Switch #2 | TP-Link T1600G-28PS V2 | Main CCTV distribution switch |
| Switch #1 | TP-Link T1600G-28PS V2 | Remote CCTV distribution switch |

Both TP-Link switches are managed switches supporting IEEE 802.1Q VLANs.

# 2. Network Topology

The resulting physical topology is:

```text
             EdgeRouter 6P
                  |
                  | eth3
                  |
          Tagged VLAN 30
                  |
                  |
        Switch #2 (Main Switch)
          TP-Link T1600G-28PS
                  |
       +----------+----------+
       |          |          |
     Port 21    Port 23    Port 1-20
       |          |          |
       |          |        CCTV Cameras
       |          |
       |         NVR
       |
       | Untagged VLAN 30
       |
     Port 2
   Switch #1
 TP-Link T1600G-28PS
       |
       +------ CCTV Cameras
              Ports 9-24
```

The two switches extend the same CCTV network.

Switch #2 connects directly to the EdgeRouter, while Switch #1 provides additional Ethernet connections for cameras in another physical location.

# 3. VLAN 30 – CCTV-IoT

## 3.1 Network configuration

| Parameter | Configuration |
|---|---|
| VLAN ID | 30 |
| VLAN Name | CCTV-IoT |
| Subnet | `192.168.30.0/24` |
| Gateway | `192.168.30.1` |
| DHCP Range | `192.168.30.50–192.168.30.200` |
| DNS | `192.168.30.1` |

The EdgeRouter provides DHCP and routing for VLAN 30.

## 3.2 Understanding VLAN port membership

The switches use the following 802.1Q terminology:

- **Untagged:** Used for ordinary endpoint connections, such as cameras and NVRs.
- **Tagged:** Used when VLAN-tagged traffic must travel between network devices.
- **Excluded:** A port that is not selected under either Tagged or Untagged membership.

PVID determines which VLAN receives incoming untagged traffic.

# 4. Switch #2 – Main CCTV Switch

**Hardware:** TP-Link T1600G-28PS V2

**Management IP:** `192.168.0.1/24`

Switch #2 is the primary distribution switch. It connects to the EdgeRouter, NVR, cameras and Switch #1.

## 4.1 Physical port assignments

| Port | Connected device | Purpose |
|---|---|---|
| 1–20 | CCTV cameras | Direct camera connections |
| 21 | Switch #1, Port 2 | Downstream switch uplink |
| 22 | Management PC | Switch administration |
| 23 | NVR | CCTV recording system |
| 24 | EdgeRouter eth3 | Main router uplink |
| 25–28 | Unused | Reserved |

## 4.2 VLAN 30 membership

| Port | Membership |
|---|---|
| 1–20 | Untagged |
| 21 | Untagged |
| 22 | Excluded |
| 23 | Untagged |
| 24 | Tagged |
| 25–28 | Excluded |

No additional tagged ports are required.

Port 24 carries tagged VLAN 30 traffic to the EdgeRouter.

## 4.3 VLAN 1 membership

VLAN 1 is retained for switch management.

| Port | Membership |
|---|---|
| 1–20 | Excluded |
| 21 | Excluded |
| 22 | Untagged |
| 23 | Excluded |
| 24 | Excluded |
| 25–28 | Excluded |

Management IP:

`192.168.0.1`

Management PC connection:

Port 22.

## 4.4 PVID configuration

| Port | PVID |
|---|---:|
| 1–20 | 30 |
| 21 | 30 |
| 22 | 1 |
| 23 | 30 |
| 24 | 1 |
| 25–28 | 1 |

Port 24 uses PVID 1 as its fallback value, while its VLAN 30 traffic is tagged.

## 4.5 Configuration backup

Navigate through the sidebar and save
the configuration in the switch's **Save Config** menu.

A configuration backup file was also saved for future recovery.

# 5. Switch #1 – Remote CCTV Switch

**Hardware:** TP-Link T1600G-28PS V2

**Management IP:** `192.168.0.2/24`

Switch #1 is installed in a separate physical location and extends the CCTV network.

Its uplink was changed from Port 1 to Port 2 during configuration.

## 5.1 Physical port assignments

| Port | Connected device | Purpose |
|---|---|---|
| 1 | Unused | Reserved |
| 2 | Switch #2, Port 21 | Uplink |
| 3 | Management PC | Switch administration |
| 4–8 | Unused | Reserved |
| 9–24 | CCTV cameras | Camera connections |
| 25–28 | Unused | Reserved |

## 5.2 VLAN 30 membership

| Port | Membership |
|---|---|
| 1 | Excluded |
| 2 | Untagged |
| 3 | Excluded |
| 4–8 | Excluded |
| 9–24 | Untagged |
| 25–28 | Excluded |

No tagged ports are required on Switch #1.

Switch #1 receives untagged VLAN 30 traffic from Switch #2.

## 5.3 VLAN 1 management

The intended management configuration is:

| Parameter | Value |
|---|---|
| VLAN ID | 1 |
| Management IP | `192.168.0.2` |
| Subnet mask | `255.255.255.0` |
| Management port | Port 3 |
| Port 3 PVID | 1 |

Port 3 is reserved for switch management.

## 5.4 PVID configuration

| Port | Purpose | PVID |
|---|---|---:|
| 1 | Unused | 1 |
| 2 | Uplink to Switch #2 | 30 |
| 3 | Management PC | 1 |
| 4–8 | Unused | 1 |
| 9–24 | CCTV cameras | 30 |
| 25–28 | Unused | 1 |

# 6. Inter-Switch Connection

The final connection between the two switches is:

| Switch | Port | VLAN membership | PVID |
|---|---|---|---:|
| Switch #2 | 21 | Untagged VLAN 30 | 30 |
| Switch #1 | 2 | Untagged VLAN 30 | 30 |

Both ports operate as access ports for VLAN 30.

This means the connection carries ordinary untagged Ethernet frames belonging to VLAN 30.

The VLAN tagging is handled at Switch #2's connection to the EdgeRouter.

# 7. Connectivity Testing and Results

Testing was conducted using laptops connected to CCTV access ports.

## 7.1 Switch #1 testing

A separate laptop was connected to Port 9 on Switch #1.

Results:

- Successfully received an IP address from the CCTV DHCP server.
- Successfully accessed the internet.
- Successfully communicated with the EdgeRouter gateway.

This verified that Switch #1 was extending the CCTV network through its uplink to Switch #2.

## 7.2 Switch #2 testing

A test laptop was connected directly to a CCTV access port on Switch #2.

The laptop received:

`192.168.30.50`

The following tests were performed:

| Test | Result |
|---|---|
| DHCP assignment | Successful |
| Ping EdgeRouter (`192.168.30.1`) | Successful |
| DNS lookup (`google.com`) | Successful |
| Switch #2 management access | Successful |

The DNS server used was `192.168.30.1`.

## 7.3 Gateway verification

The following command was successful:

```powershell
ping 192.168.30.1
```

Four packets were transmitted and four replies were received.

Packet loss: 0%.

DNS was also verified:

```powershell
nslookup google.com
```

The lookup successfully returned IPv4 and IPv6 addresses.

# 8. Important Configuration Notes

1. Switch #2 is the primary VLAN distribution switch.
2. Switch #1 extends VLAN 30 through an untagged uplink.
3. Both switches use VLAN 30 for CCTV devices.
4. VLAN 1 is retained for switch management.
5. Switch #1 and Switch #2 have separate management IP addresses.
6. Switch #1 Port 2 connects to Switch #2 Port 21.
7. Switch #2 Port 24 connects to EdgeRouter eth3.
8. The NVR is connected to Switch #2 Port 23.
9. Cameras connected to either switch should receive addresses from the same DHCP pool.

**Important:** Successful VLAN and internet connectivity does not establish firewall isolation. Firewall rules and inter-VLAN restrictions still need to be configured.

# 9. Current Deployment Status

| Component | Status |
|---|---|
| EdgeRouter CCTV VLAN interface | Operational |
| CCTV DHCP server | Operational |
| Switch #2 VLAN 30 | Configured and tested |
| Switch #2 management access | Verified |
| Switch #1 VLAN 30 | Configured and tested |
| Switch #1 uplink | Operational |
| Inter-switch connectivity | Verified |
| CCTV DHCP connectivity | Verified |
| CCTV internet connectivity | Verified |
| NVR integration | Pending |
| Firewall isolation | Pending |
| Guest VLAN | Deferred |

---

# 10. Recommended Next Steps

After completing the switch configuration, proceed with:

1. Configure firewall rules on the EdgeRouter to isolate CCTV from the production LAN.
2. Restrict unnecessary internet access from CCTV cameras.
3. Establish authorized management access to both switches.
4. Integrate the NVR into VLAN 30.
5. Verify communication between the NVR and all cameras.
6. Configure the guest network separately using VLAN 20.

**End of documentation.**