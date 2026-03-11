1. Introduction to STP

    Purpose: STP is a Layer 2 protocol designed to prevent loops in networks with redundant paths. Without STP, redundant links would cause Broadcast Storms (frames looping indefinitely) and MAC Address Flapping.

    Mechanism: It prevents loops by placing redundant ports into a Blocking State, effectively disabling them until they are needed as backups.

    Terminology: STP uses the term "Bridge," which refers to a modern Switch.

2. STP Election Process

The protocol follows a specific hierarchy to determine which ports forward traffic:
Step 1: Elect the Root Bridge

    The switch with the lowest Bridge ID (BID) becomes the Root Bridge.

    Bridge ID Components:

        Bridge Priority: 4 bits (must be in increments of 4096). Default is 32768.

        Extended System ID: 12 bits (represents the VLAN ID).

        MAC Address: 48 bits (used as the final tiebreaker).

    All ports on the Root Bridge are Designated Ports (forwarding).

Step 2: Elect Root Ports (RP)

    Every non-root switch must select one Root Port—the port with the lowest path cost to the Root Bridge.

    Standard Path Costs:

        10 Mbps (Ethernet): 100

        100 Mbps (Fast Ethernet): 19

        1 Gbps (Gigabit): 4

        10 Gbps: 2.

    Tiebreakers for RP Selection:

        Lowest cumulative cost to the Root Bridge.

        Lowest Neighbor Bridge ID.

        Lowest Neighbor Port ID.

Step 3: Elect Designated Ports (DP)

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

    Timers:

        Hello Timer: 2 seconds (frequency of BPDU sent by the Root).

        Forward Delay: 15 seconds (time spent in Listening/Learning states).

        Max Age: 20 seconds (how long a switch waits after missing BPDUs before re-evaluating).

4. STP Optional Features (The Toolkit)

    PortFast: Moves an access port immediately to the Forwarding state, bypassing transitional states. Use only on ports connected to end hosts.

    BPDU Guard: Shuts down a PortFast-enabled port if it receives a BPDU, preventing accidental loops from unauthorized switches.

    Root Guard / Loop Guard: Advanced features to protect the Root Bridge hierarchy and prevent unidirectional link loops.

5. Configuration & PVST+

    PVST+ (Per VLAN Spanning Tree): Cisco's default mode that runs a separate STP instance for each VLAN. This allows for Load Balancing by making different switches the Root for different VLANs.

    Primary/Secondary Commands:

        spanning-tree vlan [ID] root primary: Sets priority to 24576 (or 4096 less than current root).

        spanning-tree vlan [ID] root secondary: Sets priority to 28672.

    Manual Priority: spanning-tree vlan [ID] priority [value] (Value must be a multiple of 4096).