# Configuring PAT in Cisco IOS

In this example, we will have clients on the 192.168.0.0 network that will use the 1 public IP address to communicate with the outside world, in this case `30.0.0.120`  

"This assumes all interfaces are already set up with IP addresses"  

First, we need to define our outside and inside interfaces, for this example, fa0/0 is our inside and s0/0/0 is our outside
```
interface fastEthernet 0/0
ip nat inside
exit
interface serial 0/0/0
ip nat outside
exit
```