# Setting up static nat on cisco IOS

First define the outside and inside nat interfaces:  
In this example our outside is s0/0/0 and our inside is fa0/0  

```
interface fastEthernet 0/0
ip nat inside
exit
interface serial 0/0/0
ip nat outside
exit

```