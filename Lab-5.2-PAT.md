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

Then we need to configure our nat pool. In this case we only have 1 address so there will be the same IP twice when defining the range. If you had a range of IP addresses you would insert the first and then the last IP in this command:  
  
`ip nat pool TestPool 30.0.0.120 30.0.0.120 netmask 255.0.0.0`  


Next, we need to define an access list to allow our internal network to use our nat pool:  

`access-list 1 permit 192.168.0.0 0.0.0.255`  

Then we need to assign that access list to the nat pool and set it to `overload` this allows 64,000 ips to use the pool.  
`ip nat inside source list 1 pool test overload`  


Now nat should be up and running, to check the translation table use the following show command in privileged exec mode:  
The results should be close to the following once you send some traffic through the NAT:

```
R1#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 30.0.0.120:1        192.168.0.7:1      20.0.0.2:1         20.0.0.2:1
icmp 30.0.0.120:2        192.168.0.7:2      20.0.0.2:2         20.0.0.2:2
icmp 30.0.0.120:3        192.168.0.7:3      20.0.0.2:3         20.0.0.2:3
icmp 30.0.0.120:4        192.168.0.7:4      20.0.0.2:4         20.0.0.2:4
```  

# Using Simulation Mode and Protocol filters in Packet Tracer:
Simulation mode is an awesome tool in PT that we can use to help troubleshoot issues.  
We can access it by entering clicking the `simulation` button in the bottom right of PT:  
![](https://i.imgur.com/4ShnQM2.png)

Once we enter simulation mode we can select what protocols show up in it to filter out all of the unwanted noise:  

![](https://i.imgur.com/qLIaPq0.png)  


We can then see each packet's step and data along its journey using the play controls:   
![](https://i.imgur.com/qe83CRz.png)

In this case we have a simple ping to the default gateway:  
![](https://i.imgur.com/C7k0tJX.png)

we can also click on the packet and view its details:  
![](https://i.imgur.com/9ATLxFE.png)


