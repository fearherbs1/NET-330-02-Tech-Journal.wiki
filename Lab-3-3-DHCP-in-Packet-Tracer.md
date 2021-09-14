### How to create pools:  
Enter the service tab of the server and use the GUI to create the pools.  

While we did not do so in class here is an example of configuring DHCP directly on a cisco router:  
```
Floor1(config)#ip dhcp excluded-address 192.168.0.1 192.168.0.50
Floor1(config)#ip dhcp pool Floor1DHCP
Floor1(dhcp-config)#network 192.168.0.0 255.255.255.0
Floor1(dhcp-config)#default-router 192.168.0.1
Floor1(dhcp-config)#dns-server 192.168.0.1
```

### Working with serverPool:  
Note: Serverpool is the default pool and cannot be removed.  

### Assigning ip helper addresses:  
In order to assign a helper address to an interface to allow DHCP requests to cross networks use the following commands:  
Enter the interface with:  
`interface {interfacehere}`  
Then set the hepper address with:  
`ip helper-address {dhcp server address}`  

### Any issues you encountered:  
Be sure to turn on the dhcp service, At first I set everything up and did not enable the service.