# Changing internal L3 AS topology
_Copied from ETH Zürich Wiki **[1.]**_

The files `l3_routers.txt` and `l3_links.txt` describe the layer-3 topology. 
Besides the topology, additional parameters are set to different routers.
We describe these two configuration files and their parameters in the following sections.
The default configuration files shown below build the following L3 network:
![](https://github.com/nathanshakes/304_mini_internet_project/blob/673a95efc8a9124a6109b53aa799eb001063fdb8/COMPX304%20Configs/Class%20Config%20-%2084AS's-60%20student%2C%2024%20teir1%20or%20stub/config/figures/COMPX304-25-A1-AS-layout.png)

## [`l3_routers.txt`](https://github.com/nsg-ethz/mini_internet_project/tree/master/platform/config/l3_routers.txt)
This file contains all the routers in the layer-3 topology.
The following table shows an example of this configuration file. 
```
 C1     C2                         C3                          C4
-------------------------------------------------------------------
LOND   DNS		       host:d_host           	      vtysh
HAML   MEASUREMENT	       host:d_host           	      vtysh
PARI   MATRIX                  host:d_host           	      vtysh
TRGA   N/A          	      L2-UNIV:d_host		      vtysh
NEWY   N/A           	       host:d_host		      vtysh
BOST   N/A        	       host:d_host                    vtysh
ATLA   MATRIX_TARGET 	       host:d_host                    vtysh
ZURI   N/A   	   routinator:miniinterneteth/d_routinator    vtysh
```
Below is the description of each column:
* **C1:** Name of the router.
* **C2:** Service associated to the router. Only one service can be associated to a given router. The different options are listed below.
* **C3:** Information about the host or layer-2 network connected to the corresponding router. The different options are listed below.
* **C4:** Indicate wether the students can access the router container with bash or can only access the CLI, see below.
**Possible services in C2:**
- _MATRIX_: where the pings used for the connectivity matrix are sent to.
- _MATRIX_TARGET_: the destination of the pings used for the connectivity matrix.
- _DNS_: to which router the DNS container is connected to.
- _MEASUREMENT_: to which router the MEASUREMENT container is connected to.
- _N/A_: no special service.
**Possible options in C3:**\
The C3 consists of two values separated by a colon. Before the colon you can specify the following options:
- _host_: a single host is connected to the router.
- _L2-X_: the router is connected to the L2-network X. Besides the L2-network, there will also be a single host directly connected to the router.
- _routinator_: a host running routinator (for RPKI) is connected to the router.
- _krill_: a host running Krill (for RPKI) is connected to the router.
_After_ the colon, you must indicate the docker image to use for the host that is connected to the router.
You can thus plug-in any docker images you want for hosts in the mini-Internet (e.g., an image with a webserver or a VLC client).
**vtysh or linux in C4:**\
`vtysh` means the students can only access the CLI of the router
whereas anything else means the students can access the router container using bash
(via the `goto.sh` script, using the keyword `container` instead of `router`).
This is used to answer questions that require linux commands (such as configuring 6in4 tunnels).
## [`l3_links.txt`](https://github.com/nsg-ethz/mini_internet_project/tree/master/platform/config/l3_links.txt)
This file lists all the links in the layer-3 topology.
The following table shows an example of this configuration file. 
```
 C1      C2       C3    C4       C5
---------------------------------------
HAML	PARI	100mbit	0.1ms	0.1ms
HAML    LOND    100mbit 1ms	1ms
PARI	TRGA    100mbit 0.02ms	0.02ms 
PARI    LOND    100mbit 0.02ms	0.02ms 
PARI    NEWY    10mbit 	1ms	1ms
PARI    ZURI    100mbit 0.05ms 	0.05ms 
LOND    BOST    100mbit 10ms    10ms
LOND    NEWY    10mbit 	0.1ms 	0.1ms
TRGA    ZURI    1mbit 	0.1ms 	0.1ms
NEWY    BOST    100mbit 0.01ms 	0.01ms 
NEWY    ATLA    100mbit 0.1ms  	0.1ms
NEWY    ZURI    100mbit 0.01ms 	0.01ms 
ATLA    ZURI    100mbit 0.1ms  	0.1ms
```
Below is the description of each column:

* **C1:** Name of the router at one end of the link. 
* **C2:** Name of the router at the other end of the link.
* **C3:** The throughput of the link.
* **C4:** The delay of the link.
* **C5:** Link Buffer.


**[1.]** ETH Zürich Mini-Internet project GitHub wiki. Retrieved from https://github.com/nsg-ethz/mini_internet_project/wiki