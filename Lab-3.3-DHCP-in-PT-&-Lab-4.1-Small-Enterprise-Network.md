## Lab 3-3 DHCP Server in PT

### DHCP Settings
There are a few ways to configure DHCP in PT, in this lab we used the gui within a sever but a DHCP server can also be placed on a router.  

#### GUI
Fill out the following prompt Below within the DHCP section of a server:  
![](https://i.imgur.com/m6Ke5FJ.png)  

Here we can see an example config of the clinic network on a /23 subnet. 

#### Router
Here are the commands to set up a DHCP server on a router for a simple 192.168.0.0/24 network:  

Set the reserved addresses that DHCP will not give out:   
`router1(config)#ip dhcp excluded-address 192.168.0.1 192.168.0.50`    
  
Create the DHCP pool, in this case, it is named `CoolDHCPPool`:  
 `router1(config)#ip dhcp pool CoolDHCPPool`    
  
Set the Network address and the subnet for the DHCP enabled network:  
 `router1(dhcp-config)#network 192.168.0.0 255.255.255.0`    
  
Set the Default gateway for the DHCP enabled network:   
`router1(dhcp-config)#default-router 192.168.0.1`  
  
Set the dns server for the DHCP enabled Network:    
`router1(dhcp-config)#dns-server 192.168.0.1`  

### IP Helper  
If a DHCP server is not located on the main router the router needs to know where it is located in order for clients to get IP addresses.   
To accomplish this use the following command on each interface as necessary:  
Here is an example where our dhcp server is located at 192.168.1.5:  
`router1(config-if)#ip helper-address 192.168.1.5`

## Lab 4-1: Network in PT

### PT Notes:
#### Autosave
Autosave can be enabled in the preferences menu under:  
`Options ---> Prefrences ----> misalaious ---> autosave`  
Be sure to save after turning this setting on as it will not start working unless 1 manual save is done!  

#### Show Port Labels:
Port Labels can also be enabled to make it easier to see where each cable is connected:  
`Options ---> Preferences ----> "Always show port labels in logical workspace"`  

### Command Notes:
#### Show command:
The show command is super useful in troubleshooting and it can be used in many ways.  
Here are some examples: (Note these commands can only be run in priv-exec mode (the hashtag) and NOT config mode)  
Show interface config: ` show interface {interfacename}`  
Show running-config: `show run`  
Show DHCP leased addresses: `show ip dhcp binding`  
Show DHCP configured pools: `show ip dhcp pool`  

Include any notes on using Packet Tracer
Identify any issues your ran into and how you resolved- including commands to review configuration and status