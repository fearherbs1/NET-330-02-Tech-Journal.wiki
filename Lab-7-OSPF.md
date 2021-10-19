# OSPF Configuration on CISCO Devices:

This week we took a dive into OSPF for this example we will be setting up a single area OSPF on a small network.

First be sure that every interface is set up with an IP:   
`interface gx/x`  
`ip add {ip address} {subnet mask}`  
`no shut`  

First Chose a process ID and enter the config menu, for this example we will use 1 (this is from the config menu):  
`router ospf 1`  
  
Now, on each router, enter the networks using the following command for EVERY DIRECTLY CONNECTED NETWORK TO THAT SPECIFIC ROUTER:  
For example, If we have a router with 2 interfaces, 192.168.1.1/24 and 192.168.2.1/24, both of those networks would be entered:  
Note: Be sure to use a wildcard mask, not the normal subnet mask. A wildcard mask is the inverse of the networks subnet mask:      

`network 192.168.1.0 0.0.0.255 area 0`    
`network 192.168.2.0 0.0.0.255 area 0`  


Note that we are using area 0 as this is a single area OSPF configuration.   


# Add Authentication to OSPF
Our current setup does not have any authentication, enabling it will make our system more secure.   

First, enable md5 based authentication on all routers for the ospf process id:  
```
enable
conf t
router ospf 1 
area 0 authentication message-digest
exit

```

Then, on every interface that is using OSPF apply the password:  
```
interface g0/0
ip ospf message-digest-key 1 md5 passw0rd123
```
Done! now it will take a bit to converge, but your new neighbors will now be transferring routing data securely!
