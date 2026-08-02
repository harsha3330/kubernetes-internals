Overlay networking

Overlay networking creates a virtual network on top of another network.
Instead of sending Pod packets directly over Ethernet, it wraps them inside another packet.

Think of it as putting one envelope inside another.

Original packet:

Pod A --> Pod B

Overlay encapsulates it:

Outer Packet

+----------------------------+
| Host A IP                  |
| Host B IP                  |
|                            |
| Inner Packet               |
|   Pod A IP                 |
|   Pod B IP                 |
|   TCP                      |
|   HTTP                     |
+----------------------------+

This is called encapsulation.



Example: 

Machine A
Host IP: 192.168.1.10
Pod IP: 10.244.1.2

Machine B
Host IP: 192.168.1.20
Pod IP: 10.244.2.3

Pod A sends
Source = 10.244.1.2
Destination = 10.244.2.3

The physical network has no idea what
10.244.x.x

Outer IP
Source = 192.168.1.10
Destination = 192.168.1.20

Payload
Source = 10.244.1.2
Destination = 10.244.2.3

(CNI plugins keep an internal mapping of the pod to node ip so we it would know the destination)


Pod
↓
veth
↓
Bridge
↓
Overlay agent
(Calico VXLAN,
Flannel,
Cilium,
Weave...)
↓
eth0
↓
Physical network