ip addr

--> lo,en0
--> lo,eth0


What is eth0?
Think of it as a network port.
Just like a USB port lets data go to a USB device, a network interface lets data enter and leave a machine.
Without a network interface, a machine cannot communicate

  Application
      │
      ▼
    Kernel
      │
      ▼
     eth0
      │
      ▼
   Network



Every Interface has an address : 

eth0
IP: 192.168.1.10
MAC: AA:BB:CC:DD


The IP identifies the machine on the network.
The MAC identifies the network interface on the local Ethernet network.



A switch connects devices in the same local network and forwards Ethernet frames to the correct port based on the destination MAC address.

A switch forwards Ethernet frames within the same local network (Layer 2). A router routes IP packets between different networks (Layer 3).