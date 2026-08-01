              Linux Kernel
        +-----------------------+
        |                       |
        |   TCP/IP Stack        |
        |                       |
        +----------+------------+
                   |
             Network Interface
                   |
             Ethernet/WiFi/etc.


A network interface is the point where a computer connects to a network.
Think of it as a door through which packets enter and leave a network stack.

The network stack doesn't send packets directly to a cable—it sends them to a network interface, and the interface transmits them ( eth0 )



Every interface has properties

Run
ip addr
You might see:

2: eth0:
    link/ether 00:16:3e:11:22:33
    inet 192.168.1.20/24

The interface has:
a name
a MAC address
one or more IP addresses
MTU
statistics
state (UP/DOWN)