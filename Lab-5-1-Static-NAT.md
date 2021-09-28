# Setting up static nat on cisco IOS

First, define the outside and inside nat interfaces:  
In this example our outside is s0/0/0 and our inside is fa0/0  

```
interface fastEthernet 0/0
ip nat inside
exit
interface serial 0/0/0
ip nat outside
exit
```

Now we can create our static nat rule:
in this example we are making a webserver on `10.0.10.2` accessible on an internal network as `50.0.0.1`   

`ip nat inside source static 10.0.0.2 50.0.0.1`  