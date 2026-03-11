# Spanning Tree Protocol (STP)

## Introduction to STP

**Purpose:** STP is a Layer 2 protocol designed to prevent loops in networks with redundant paths. Without STP, redundant links would cause Broadcast Storms (frames looping indefinitely) and MAC Address Flapping.

**Mechanism:** It prevents loops by placing redundant ports into a Blocking State, effectively disabling them until they are needed as backups.

**Terminology:** STP uses the term "Bridge," which refers to a modern Switch.

## STP Election Process

The protocol follows a specific hierarchy to determine which ports forward traffic:

### Step 1: Elect the Root Bridge

The switch with the lowest Bridge ID (BID) becomes the Root Bridge.

**Bridge ID Components:**
- **Bridge Priority:** 4 bits (must be in increments of 4096). Default is 32768.
- **Extended System ID:** 12 bits (represents the VLAN ID).
- **MAC Address:** 48 bits (used as the final tiebreaker).

All ports on the Root Bridge are Designated Ports (forwarding).

### Step 2: Elect Root Ports (RP)

Every non-root switch must select one Root Port—the port with the lowest path cost to the Root Bridge.

**Standard Path Costs:**
- 10 Mbps (Ethernet): 100
- 100 Mbps (Fast Ethernet): 19
- 1 Gbps (Gigabit): 4
- 10 Gbps: 2

**Tiebreakers for RP Selection:**
- Lowest cumulative cost to the Root Bridge
- Lowest Neighbor Bridge ID
- Lowest Neighbor Port ID

### Step 3: Elect Designated Ports (DP)

Each collision domain (link) must have exactly one Designated Port.

The switch with the lowest path cost to the root on that segment wins the DP role. If costs tie, the switch with the lower BID wins.

Remaining ports are Non-designated (Blocking).

3. STP Port States and Timers

Stable STP networks utilize two main states, with transitional states used during topology changes:
State	Role	Function
Blocking	Non-designated	Drops regular traffic; only receives BPDUs.
Listening	Transitional	Sends/receives BPDUs; does not learn MAC addresses (15s).
Learning	Transitional	Sends/receives BPDUs; learns MAC addresses (15s).
Forwarding	RP / DP	Normal operation (sends/receives traffic and BPDUs).

## STP Port States and Timers

Stable STP networks utilize two main states, with transitional states used during topology changes:

| State | Role | Function |
|-------|------|----------|
| Blocking | Non-designated | Drops regular traffic; only receives BPDUs. |
| Listening | Transitional | Sends/receives BPDUs; does not learn MAC addresses (15s). |
## STP Optional Features (The Toolkit)

- **PortFast:** Moves an access port immediately to the Forwarding state, bypassing transitional states. Use only on ports connected to end hosts.
- **BPDU Guard:** Shuts down a PortFast-enabled port if it receives a BPDU, preventing accidental loops from unauthorized switches.
- **Root Guard / Loop Guard:**ow long a switch waits after missing BPDUs before re-evaluating)
5. Configuration & PVST+

    PVST+ (Per VLAN Spanning Tree): Cisco's default mode that runs a separate STP instance for each VLAN. This allows for Load Balancing by making different switches the Root for different VLANs.
## Configuration & PVST+

**PVST+ (Per VLAN Spanning Tree):** Cisco's default mode that runs a separate STP instance for each VLAN. This allows for Load Balancing by making different switches the Root for different VLANs.

**Primary/Secondary Commands:**
- `spanning-tree vlan [ID] root primary` - Sets priority to 24576 (or 4096 less than current root)
- `spanning-tree vlan [ID] root secondary` - Sets priority to 28672

**Manual Priority:**
- `spanning-tree vlan [ID] priority [value]` - Value must be a multiple of 4096
## Rapid Spanning Tree Protocol

1. Comparison of Spanning Tree Versions
 Rapid Spanning Tree Protocol (RSTP)

## Comparison of Spanning Tree Versions

Understanding the evolution of STP helps in choosing the right version for different network scales:

- **Classic STP (802.1D):** The original industry standard. It uses a single instance for all VLANs and is slow, taking up to 50 seconds to converge [02:35].
- **PVST+ (Cisco Proprietary):** Runs a separate STP instance for each VLAN, allowing for load balancing by blocking different ports for different VLANs, but remains slow [03:10].
- **RSTP (802.1W):** The industry standard for fast convergence. However, like 802.1D, it only supports one STP instance for all VLANs (no load balancing) [04:34].
- **Rapid PVST+ (Cisco Proprietary):** Combines the fast convergence of RSTP with per-VLAN instances. This is the default on most modern Cisco switches [05:01].
- **MSTP (802.1s):**
RSTP is an "evolution, not a revolution" of STP. It maintains the same election rules for the root bridge, root ports, and designated ports [09:04].

    Fast Convergence: Unlike classic STP which relies on fixed timers (Listening/Learning), RSTP uses a bridge-to-bridge handshake mechanism to move ports directly to the forwarding state [07:42].

    Port Cost Updates: RSTP uses expanded cost values to accommodate high-speed interfaces, such as 20,000 for 1 Gbps and 2,000 for 10 Gbps [10:14].
## Key Mechanics of RSTP

RSTP is an "evolution, not a revolution" of STP. It maintains the same election rules for the root bridge, root ports, and designated ports [09:04].

- **Fast Convergence:** Unlike classic STP which relies on fixed timers (Listening/Learning), RSTP uses a bridge-to-bridge handshake mechanism to move ports directly to the forwarding state [07:42].
- **Port Cost Updates:**
## Port States and Roles

RSTP simplifies the complexity of port operations:

**Three Port States:**
- It combines "Blocking," "Disabled," and "Listening" into a single Discarding state [11:17]
- The other two states are Learning and Forwarding

**Four Port Roles:**
- **Root Port:** Closest port to the root bridge [12:02]
- **Designated Port:** The port on a segment that sends the best BPDU [12:42]
- **Alternate Port:** A backup for the root port; it receives a superior BPDU from another switch [13:12]
- **Backup Port:** A backup for a designated port; it receives a superior BPDU from the same switch (typically only occurs when hubs are used) [17:44]

    BPDU Differences: RSTP BPDUs are identified as Version 2. Additionally, all switches originate their own BPDUs every 2 seconds, rather than just forwarding the root's BPDU [23:47].

## Integrated Features and BPDU Changes

Several optional classic STP features are built into RSTP by default:

- **Built-in Features:** RSTP includes the functionality of UplinkFast, BackboneFast, and PortFast (referred to as Edge Ports) [16:14]
- **BPDU Differences:** RSTP BPDUs are identified as Version 2. Additionally, all switches originate their own BPDUs every 2 seconds, rather than just forwarding the root's BPDU [23:47]
- **Faster Aging:** RSTP considers a neighbor "lost" if it misses 3 BPDUs (6 seconds), compared to the 20 seconds required by classic STP [25:26]

    Shared: A half-duplex connection to a hub (rare in modern networks) [27:40].
## RSTP Link Types

Link types help the switch determine how to transition ports:

- **Edge Port:** Connected to end hosts. These skip the negotiation process and move straight to forwarding (configured via `spanning-tree portfast`) [27:03]
- **Point-to-Point:** A direct full-duplex connection between two switches [27:32]
- **Shared:** A half-duplex connection to a hub (rare in modern networks) [27:40]## Configuration Commands

- **Enable Rapid PVST+:** `spanning-tree mode rapid-pvst` [21:03]
- **Verification:** `show spanning-tree` will display "Protocol RSTP" when enabled [21:35]

---

For more details, you can view the video here: [https://youtu.be/EpazNsLlPps?si=B5kfu2h4-6T8m-tV1](https://youtu.be/EpazNsLlPps?si=B5kfu2h4-6T8m-tV1)