```
R3(config)#ip acc
R3(config)#ip access-list st
R3(config)#ip access-list standard ?
  <1-99>  Standard IP access-list number
  WORD    Access-list name
R3(config)#ip access-list standard STND-1
R3(config-std-nacl)#?
  <1-2147483647>  Sequence Number
  default         Set a command to its defaults
  deny            Specify packets to reject
  exit            Exit from access-list configuration mode
  no              Negate a command or set its defaults
  permit          Specify packets to forward
  remark          Access list entry comment
R3(config-std-nacl)#deny
R3(config-std-nacl)#deny ?
  A.B.C.D  Address to match
  any      Any source host
  host     A single host address
R3(config-std-nacl)#deny 192.168.11.0/24 ?
% Unrecognized command
R3(config-std-nacl)#deny 192.168.11.0 ?
  A.B.C.D  Wildcard bits
  <cr>
R3(config-std-nacl)#deny 192.168.11.0 0.0.0.255 ?
  <cr>
R3(config-std-nacl)#deny source 192.168.11.0 0.0.0.255
                         ^
% Invalid input detected at '^' marker.
	
R3(config-std-nacl)#deny 192.168.11.0 0.0.0.255
R3(config-std-nacl)#perm
R3(config-std-nacl)#permit any
R3(config-std-nacl)#exit
R3(config)#interface s0/0/0
R3(config-if)#ip acc
R3(config-if)#ip access-group STND-1 in
R3(config-if)#

```
# ACL Commands:
## Standard Access List
Here are the basic steps to create an access list.   
In this example, we are going to block all traffic from 192.168.1.1/24. 

First, we create the list and give it a name:  
`ip access-list standard BLOCK_LIST_1`    

This will enter us into the config for that list now we can block the subnet we want:    
`deny source 192.168.11.0 0.0.0.255`  



# Cheat sheet:

Below is a cool cheat sheet I found that also covers these commands. 

![](https://i.imgur.com/cjcysWT.png)

Source: https://packetlife.net/media/library/14/IOS_IPv4_Access_Lists.pdf 