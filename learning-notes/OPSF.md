# OSPF Knowledge & Commands (CCNA Day 26)

## 1. OSPF Fundamentals

- **Type:** Link-state dynamic routing protocol.
- **Algorithm:** Uses Dijkstra's algorithm (Shortest Path First - SPF) to calculate the best path [[04:05]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=4m5s).
- **Versions:**
  - **OSPFv2:** Used for IPv4 [[04:21]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=4m21s).
  - **OSPFv3:** Used for IPv6 (can also support IPv4) [[04:42]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=4m42s).
- **Data Structures:**
  - **LSA (Link State Advertisement):** Information about a router's links and status [[04:59]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=4m59s).
  - **LSDB (Link State Database):** A complete map of the network area built from LSAs. All routers in an area must have an identical LSDB [[05:07]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=5m7s).
- **LSA Aging:** LSAs are refreshed every 30 minutes by default [[08:17]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=8m17s).

## 2. OSPF Area Concepts [[09:09]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=9m9s)

- **Area 0 (Backbone Area):** The central area that all other areas must connect to [[11:15]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=11m15s).
- **Router Types:**
  - **Internal Router:** All interfaces belong to the same area [[12:33]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=12m33s).
  - **ABR (Area Border Router):** Connects multiple areas; maintains a separate LSDB for each [[13:03]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=13m3s).
  - **Backbone Router:** Any router with at least one interface in Area 0 [[13:59]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=13m59s).
  - **ASBR (Autonomous System Boundary Router):** Connects the OSPF network to external domains like the Internet [[27:03]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=27m3s).
- **Route Types:**
  - **Intra-area:** Destination is within the same area [[14:38]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=14m38s).
  - **Inter-area:** Destination is in a different area [[15:00]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=15m0s).

## 3. Router ID Selection Order [[24:46]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=24m46s)

1. Manually configured `router-id`.
2. Highest IP address on any Loopback interface.
3. Highest IP address on any active physical interface.

## 4. Key Configuration Commands

- **Enter OSPF Process:** `router ospf <process-id>` (Process ID is locally significant) [[19:15]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=19m15s).
- **Activate OSPF on Interfaces:** `network <network-address> <wildcard-mask> area <area-id>` [[20:28]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=20m28s).
- **Set Router ID:** `router-id <id>` [[25:26]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=25m26s).
- **Reset OSPF Process:** `clear ip ospf process` (Required for router-id changes to take effect) [[25:44]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=25m44s).
- **Passive Interface:** `passive-interface <interface-id>` (Stops sending Hellos while still advertising the subnet) [[23:08]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=23m8s).
- **Advertise Default Route:** `default-information originate` [[24:02]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=24m2s).
- **Adjust Administrative Distance:** `distance <value>` (Default is 110) [[28:51]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=28m51s).
- **Configure ECMP Paths:** `maximum-paths <number>` (Default is 4) [[28:00]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=28m0s).

## 5. Verification Commands

- `show ip protocols`: Displays OSPF process ID, Router ID, areas, and passive interfaces [[24:22]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=24m22s).
- `show ip route`: Displays learned OSPF routes [[23:48]](https://www.youtube.com/watch?v=pvuaoJ9YzoI&t=23m48s).

---

**Video Source:** [https://www.youtube.com/watch?v=pvuaoJ9YzoI](https://www.youtube.com/watch?v=pvuaoJ9YzoI)