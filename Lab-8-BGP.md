# BGP Configuration for Cisco Devices:
BGP is essential to running the internet as we know it. Below are some sample configuration steps for cisco devices:  


Define BGP instance:  
This command enters the bgp config menu, be sure to use the correct AS number!    
`Router(config)#router bgp {AS Number}`    

Add a BGP peer:
BGP peers are manually configured, so each neighbor has to be configured this way as well:    
`Router(config-router)# neighbor {ip of neighbor} remote-as {neighbor AS number}`  
