Docker Networking: 

➜  ~ docker network inspect kind
[
    {
        "Name": "kind",
        "Id": "9396a684de4a094fc9f0489df64afc2285151f52e05f89650fc058fe1695c2a9",
        "Created": "2026-07-29T22:22:46.68179171+05:30",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv4": true,
        "EnableIPv6": true,
        "IPAM": {
            "Driver": "default",
            "Options": {},
            "Config": [
                {
                    "Subnet": "fc00:f853:ccd:e793::/64"
                },
                {
                    "Subnet": "172.18.0.0/16",
                    "Gateway": "172.18.0.1" --> switch
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Ingress": false,
        "ConfigFrom": {
            "Network": ""
        },
        "ConfigOnly": false,
        "Containers": {
            "05272f998ddc133d726abe90b3ad22a8b2c0f59ae545bec243bd7f2462c67195": {
                "Name": "kind-control-plane",
                "EndpointID": "3ec7638e735f54007b137621ebce38eeafd5379c52498bf6b59a4464d9b226e9",
                "MacAddress": "76:38:a3:97:72:36",
                "IPv4Address": "172.18.0.3/16",
                "IPv6Address": "fc00:f853:ccd:e793::3/64"
            },
            "fc010c87908c519231de7afb7ec8c9fa7ebf82fe595764c237438803fca8fbe1": {
                "Name": "kind-worker",
                "EndpointID": "e19cdd5520cd3d43b38b679a94202754a2831f5185ba82a281524c73c3146337",
                "MacAddress": "02:e7:4c:07:87:cb",
                "IPv4Address": "172.18.0.2/16",
                "IPv6Address": "fc00:f853:ccd:e793::2/64"
            }
        },
        "Options": {
            "com.docker.network.bridge.enable_ip_masquerade": "true",
            "com.docker.network.driver.mtu": "1500"
        },
        "Labels": {}
    }
]



Veth + Bridge ---> pod -- pod networking



A Pod gets its network by plugging one end of a virtual Ethernet cable into the Pod and the other end into the node's network.

Everything else—bridges, routes, iptables, kube-proxy, overlay networking—is built on top of that simple idea.



                Docker Bridge (172.18.x.x)
          =====================================
           |                                 |
           |                                 |
+----------------------+          +----------------------+
| Control Plane Node   |          | Worker Node         |
|                      |          |                     |
| eth0                 |          | eth0                |
|                      |          |                     |
|      cni0            |          |      cni0           |
|    ----+----         |          |    ----+----        |
|    |       |         |          |    |       |        |
|  veth     veth       |          |  veth     veth      |
|    |       |         |          |    |       |        |
| Pod A   Pod C        |          | Pod B   Pod D       |
+----------------------+          +----------------------+