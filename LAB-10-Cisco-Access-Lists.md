# ACL Commands:
## Standard Access List
Here are the basic steps to create an access list.   
In this example, we are going to block all traffic from 192.168.1.1/24. 

First, we create the list and give it a name:  
`ip access-list standard BLOCK_LIST_1`    

This will enter us into the config for that list now we can block the subnet we want:    
`deny source 192.168.11.0 0.0.0.255`  

Then we need to add another statement to this list to allow all other traffic through:
**Note that the order of the statements matters!**  
`permit any`  

We can then exit out and enter the interface we want to apply the ACL to:
`interface fa0/1`    

And then apply it and add our direction (in or out):  
`ip access-group BLOCK_LIST_1 {direction}`

## Extended ACLs
we can also use extended ACLs for more granular control: the process is quite similar:
First, we create the list and give it a name:    
`ip access-list extended BLOCK_LIST_2`  

Then we add our rules here we have much more control below is just an example: 
more options can be seen in the cheat sheet below   

`permit ip {source address} {source subnet} {destination address} {destination subnet}`

Once we finish our list we apply it to an interface via the same way as a standard:  
`interface fa0/1`   
`ip access-group BLOCK_LIST_2{direction}`  


# Cheat sheet:

Below is a cool cheat sheet I found that also covers these commands. 

![](https://i.imgur.com/cjcysWT.png)

Source: https://packetlife.net/media/library/14/IOS_IPv4_Access_Lists.pdf 