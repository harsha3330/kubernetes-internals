              Linux Host

           +-----------------+
           |      br0        |
           | 192.168.1.1/24  |
           +-----------------+
             |             |
             |             |
        veth pair      veth pair
             |             |
            ns1           ns2
        192.168.1.2     192.168.1.3



Creating NS : 
sudo ip netns add ns1
sudo ip netns add ns2 


Creating bridge: 
sudo ip link add br0 type bridge
sudo ip link set br0 up
sudo ip addr add 192.168.1.1/24 dev br0
ip addr show br0

Creating Veth Pair (It is like a ethernet cable connecting to 2 sides):
sudo ip link add veth1 type veth peer name eth0-ns1
sudo ip link set eth0-ns1 netns ns1 ( connecting to ns )
sudo ip link set veth1 master br0 ( connecting to bridge )
sudo ip link set veth1 up

Configure ns1:
sudo ip netns exec ns1 ip link set lo up
sudo ip netns exec ns1 ip link set eth0-ns1 name eth0
sudo ip netns exec ns1 ip addr add 192.168.1.2/24 dev eth0
sudo ip netns exec ns1 ip addr