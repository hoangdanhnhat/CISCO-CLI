## IPv4 Header

- IPv4 header : min length = 20, max length = 60 bytes

## Routing

### Routing table

- When "no shut" command on an interface, a **connected route** and a **local route** is automatically added.

- A connected route is a route to the network the interface is connected to.

- A local route is a rouite to the exact IP address configured on the interface ( e.g 192.168.1.1/32 ). If the interface receive a packet with this dest IP, it knows the packet is for it.

- Add a static route: ip route *ip-address* *netmask* *next-hop*



