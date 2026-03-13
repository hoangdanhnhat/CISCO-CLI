# EtherChannel Study Notes (CCNA Day 23)

> Summarizes the core concepts, protocols, and commands for EtherChannel as presented in Jeremy's IT Lab (CCNA Day 23).

---

## 🧠 Core Concepts

- **Definition:** A technology that groups multiple physical Ethernet links into a single logical link called a Port-Channel. This increases aggregate bandwidth and provides redundancy.
- **STP Interaction:** Spanning Tree Protocol treats the entire EtherChannel bundle as a single interface. This prevents loops while allowing all physical ports in the bundle to stay in a "Forwarding" state.
- **Load Balancing:** Traffic is distributed across the physical links based on "flows." To ensure frames within a single flow arrive in order, they are always mapped to the same physical interface.
- **Prerequisites for Bundling:** For an EtherChannel to form, all member interfaces must match in:
  - ✅ **Speed & Duplex**
  - ✅ **Switchport Mode** (Access vs. Trunk)
  - ✅ **VLAN settings** (Native VLAN and Allowed VLANs)

<br>

## ⚙️ EtherChannel Protocols & Modes

There are three ways to negotiate an EtherChannel:

| Method | Protocol | Modes | Description |
| :--- | :--- | :--- | :--- |
| **LACP** | IEEE 802.3ad (Standard) | `active`, `passive` | The industry standard. Recommended for multi-vendor environments. |
| **PAgP** | Cisco Proprietary | `desirable`, `auto` | Cisco's older proprietary negotiation protocol. |
| **Static** | None | `on` | No protocol used; forces the interface to bundle without negotiation. |

> [!NOTE]
> Negotiation only occurs if at least one side is in an `active` or `desirable` mode. If both sides are `passive` or `auto`, the channel **will not** form.

<br>

## 🛠️ Configuration Commands

### 1️⃣ Creating the EtherChannel (Layer 2)

```bash
# Select the physical interfaces
Switch(config)# interface range g0/0 - 1

# Assign to a channel group and select mode
Switch(config-if-range)# channel-group 1 mode [active | passive | desirable | auto | on]
```

### 2️⃣ Configuring the Logical Interface

```bash
# Enter the logical Port-Channel interface
Switch(config)# interface port-channel 1

# Any configuration here applies to all member physical interfaces
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 10,20
```

### 3️⃣ Layer 3 EtherChannel (Routed)

```bash
Switch(config)# interface range g0/0 - 1
Switch(config-if-range)# no switchport
Switch(config-if-range)# channel-group 1 mode active

Switch(config)# interface port-channel 1
Switch(config-if)# no switchport
Switch(config-if)# ip address 192.168.1.1 255.255.255.0
```

### 4️⃣ Load Balancing Adjustment

```bash
# Change how traffic is distributed (Global Configuration)
Switch(config)# port-channel load-balance [src-mac | dst-mac | src-dst-ip | etc.]
```

<br>

## 🔍 Verification Commands

| Command | Description |
| :--- | :--- |
| `show etherchannel summary` | **The most important command.** Look for flags like `P` (bundled in port-channel) and `U` (in use). |
| `show etherchannel load-balance` | Displays the current load-balancing hash algorithm. |
| `show interfaces port-channel [num]` | Shows the status and bandwidth of the logical interface. |
| `show interfaces trunk` | Verify that the Po1 interface is acting as a trunk. |