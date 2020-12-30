Welcome to the IPRoutingLab wiki!

# Configuring Routers
***
Before configuring the routers, you need to refer to the [topology](https://github.com/anakpambarep/IPRoutingLab/blob/main/Topology_Adjar2020.jpg). The scenario we suggest is to run OSPF on AS100, RIP on AS200, and iBGP on AS300, while eBGP for the inter-as networks. All routers are using a docker image based on [FRR](https://hub.docker.com/r/frrouting/frr). You also need to follow all preliminary commands as described in [README](https://github.com/anakpambarep/IPRoutingLab/blob/main/README.md)

# Configuring OSPF and eBGP on AS100
***
There are 3 routers in this AS100: R1, R2, and BR01. There are also several network prefixes:
* client1 = 10.10.1.0/24 as OSPF area 1 and client2 = 10.10.2.0/24 as OSPF area 2
* router12 = 10.10.0.0/29, router1 = 10.10.0.8/29, and router2 = 10.10.0.16/29 as OSPF area 0

1. Use your terminal console to access FRR configuration console on each router:
- `$ docker exec -it R1 vtysh`
> if you are new to vtysh, please read FRR [User Guide](http://docs.frrouting.org/en/latest/) to continue with steps 2 to 6 below, you must first enter each router by running the above command and change R1 or R2 or BR01 as needed
2. OSPF on router R1:
- `R1# configure terminal`
> you can also an alias command such as conf t
- `R1(config)# router ospf`
> this is a start to configure OSPF
- `R1(config-router)# network 10.10.1.0/24 area 1`
> defining network prefix for area 1
- `R1(config-router)# network 10.10.0.0/29 area 0`
> defining network prefix for area 0 (backbone area)
- `R1(config-router)# network 10.10.0.8/29 area 0`
- `R1(config-router)# exit`
- `R1(config)# exit`
- `R1# write`
> when you finished configuring all network prefixes attach to R1, you can end the configuration session and save ("write" command) the FRR configuration after typing "exit" several times, or if you just want to leave the session - press "Ctrl+d" button
