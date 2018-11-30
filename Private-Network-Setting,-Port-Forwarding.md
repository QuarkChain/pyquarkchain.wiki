You need to set the port forwarding to enable our new p2p mode, which allows traffic to the port in security group settings. 

### Port Forwarding
There are two ways to setup port forwarding. You can either choose the UPnP mode or setup port forwarding manually.
If you are on a private network (e.g. running QuarkChain cluster from a laptop which connects to a router and then internet), you can:

1. Turns on UPnP module which automatically searches for a router that supports UPnP and set up appropriate port forwarding using UPnP protocol
run with --upnp to set up the port forwarding automatically, but there are chances that your router does not support UPnP

2. We recommend to set up port forwarding manually according to the router's instructions. In this case, you will need access to the router control. Like Ethereum, QuarkChain requires a UDP port for node discovery and a TCP port for peer connections, normally they would be the same port number. You can see the following [video](https://www.youtube.com/watch?v=lNeDoOYhaPE) to know how to setup port forwarding manually.


Both TCP and UDP for port 39291 need to be open. Here is an example of port forwarding.

![](https://i.imgur.com/Xu3TXn1.png)



NOTE if you run QuarkChain on AWS, you don't need this, because AWS assigns public IP to its instances. 

Read https://github.com/QuarkChain/pyquarkchain/wiki/Networking#commandline-flags-explained for details on the command line flags of networking.