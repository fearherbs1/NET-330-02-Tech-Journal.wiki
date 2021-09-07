### Commands to navigate different modes on a Cisco Switch/Router:  
enter privileged mode:  
`enable`  
enter config mode:  
`config t`  
save config (must be in privileged mode):  
`copy run start`  
Help command:  
`?`  

### Commands to create VLANS on a switch  
Use the following command while in config mode:  
`vlan x`  
where x is the vlan number.  
Then set the name with  
`name coolVlan`  

### Setting access and trunk ports on switch  
enter the inerface menu:  
`interface fa0/1`  
Then set the port to trunk or access:  
Trunk:  
`switchport mode trunk`  
Access:  
`switchport mode access`  

### Configure interfaces in "ranges"  
`interface range fa0/x-y`  
where x and y are the interface numbers