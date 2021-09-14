How to create pools:  

Working with serverPool:  
Note: Serverpool is the default pool and cannot be removed.  

Assigning ip helper addresses:  
In order to assign a helper address to an interface to allow DHCP requests to cross networks use the following commands:  
Enter the interface with:  
`interface {interfacehere}`  
Then set the hepper address with:  
`ip helper-address {dhcp server address}`  

Any issues you encountered:  
Be sure to turn on the dhcp service, At first I set everything up and did not enable the service.