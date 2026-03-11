## Switch

- Enable secret (more secure than password):

```
enable secret SECRET-HERE
```

- Canceling command:

```
add "no" in the beginning of the command
```

- Display current running, active configuration file

```
show running-config | sh run
```

- Save the configuration:

```
write | write memory | copy running-config startup-config
```

- Show interfaces status:

```
show interfaces status
```



## Router

- Show ip address of interfaces:

```
show ip interface brief | sh ip int br
```

- Config IP on a interface:

```
conf t
interface gigabitethernet 0/0 | in g0/0
ip address 10.255.255.254 255.0.0.0
no shutdown
```

- Show routing table

```
show ip route
```

## VLAN

### Switch

- VLAN Creation and Access Ports

Before you can route traffic, you have to define the VLANs and assign physical ports to them.

```
vlan [id]	Enters VLAN configuration mode (e.g., vlan 10).
name [name]	Assigns a descriptive name to the VLAN.
switchport mode access	Sets the interface to permanent access mode.
switchport access vlan [id]	Assigns the interface to a specific VLAN.
```

- Trunking (802.1Q)

Trunks carry traffic for multiple VLANs over a single physical link, typically between two switches or a switch and a router.

```
switchport trunk encapsulation dot1q	Sets encapsulation (required on older 3560/3750 models).
switchport mode trunk
switchport trunk allowed vlan [ids]	Crucial: Limits which VLANs can cross the trunk (security best practice).
switchport trunk native vlan [id]	Sets the VLAN for untagged traffic (must match both ends).
```

- Troubleshoot

```
show vlan brief: See which ports are assigned to which VLANs.
show interfaces trunk: Check if your trunk is actually "trunking" and which VLANs are
```

### Router

- Router-on-a-Stick (ROAS)

Since a standard Layer 2 switch cannot route between VLANs, you use a router with "sub-interfaces." Each sub-interface acts as the Default Gateway for a specific VLAN.

```
interface [type] [number].[sub-id]	Creates a virtual sub-interface (e.g., g0/0.10).
encapsulation dot1Q [vlan-id]	Tells the router which VLAN tag to look for.
ip address [address] [mask]	Sets the Default Gateway IP for that VLAN.
```

### Inter-VLAN routing via SVI ( Switch Virtual Interface )

- Switch:

Switch Layer 3 connection configuration:

```
default int [int-name]
ip routing
int [interface-name]
no switchport
ip add [ip] [mask]
exit
ip route 0.0.0.0 0.0.0.0 [router-interface]
```

SVI Configuration:

```
interface vlan10
ip add 192.168.1.62 255.255.255.192
no shut
```

## DTP/VTP

Dynamic Trunking Protocol (DTP) Commands

DTP allows switches to negotiate whether a port should be an access port or a trunk port.

    switchport mode dynamic desirable: Configures the interface to actively attempt to negotiate a trunk link with the neighbor [03:55].

    switchport mode dynamic auto: Configures the interface to be in a passive state; it will form a trunk only if the neighboring device initiates the negotiation [05:56].

    show interfaces [interface-id] switchport: Displays the administrative and operational status of a specific interface, including whether DTP is enabled [04:34].

    switchport nonegotiate: Disables DTP negotiation on the interface. This is recommended for security purposes [10:52].

    switchport trunk encapsulation dot1q: Manually sets the trunking encapsulation. On switches that support both ISL and dot1q, this must be set before manually configuring a port as a trunk [11:55].

VLAN Trunking Protocol (VTP) Commands

VTP allows VLAN configurations to be synchronized across multiple switches from a central server.

    show vtp status: The primary command to check VTP configuration, including the VTP version, domain name, operating mode, and configuration revision number [17:26].

    vtp domain [domain-name]: Sets the VTP domain. Switches will only synchronize VLAN information with others in the same domain [19:09].

    vtp mode server: Sets the switch to server mode (default), allowing it to create, modify, and delete VLANs [14:50].

    vtp mode client: Sets the switch to client mode. Clients cannot change VLAN configurations but will synchronize their database to the server [16:30].

    vtp mode transparent: Sets the switch to transparent mode. It does not synchronize its VLAN database with the server but will forward VTP advertisements to other switches [22:04].

    vtp version [1 | 2 | 3]: Changes the VTP version running on the switch [25:31].

    show vlan brief: Used to verify that VLANs have been successfully synchronized across the VTP domain [20:28].