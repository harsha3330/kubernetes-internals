ip <object> <action> <arguments>
where:
object = what you're manipulating (link, addr, netns, route, etc.)
action = what you want to do (add, set, show, delete)
arguments = the details


Examples:

Command	           Object	      Action	       Meaning
ip link add	      Interface	      Create	Create a network interface
ip link set	      Interface	      Modify	Change interface state or properties
ip link show	  Interface	       Show	    List interfaces
ip addr add	      Address	       Add	    Assign an IP address
ip addr show	  Address	       Show	    Display IP addresses
ip route add	  Route	           Add	    Add a routing rule
ip route show	  Route	           Show	    Display routing table
ip netns add	  Namespace	      Create	Create a network namespace
ip netns exec	  Namespace	      Execute	Run a command inside a namespace