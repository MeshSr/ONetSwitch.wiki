###LogiCORE IP AXI Ethernet
This core provides additional functionality and ease of use related to Ethernet. Based on the configuration, this IP creates interface ports, instantiates required helper cores, and also connects these cores. Helper cores for this IP are the `Xilinx LogiCORE IP Tri-Mode Ethernet MAC` (TEMAC) and `Xilinx LogiCORE IP Ethernet 1000Base-X PCS/PMA or SGMII`. Additional functionality is provided using the axi_ethenet_buffer helper core.  

#####LogiCORE IP Ethernet 1000Base-X PCS/PMA or SGMII  
A fully verified solution for generating Ethernet 1000BASE-X Physical Coding Sublayer/Physical Medium Attachment (PCS/PMA) or Serial Gigabit Media Independent Interface (SGMII) core.  

#####LogiCORE IP Tri-Mode Ethernet MAC  
The Tri-Mode Ethernet Media Access Controller (TEMAC) solution comprises the 10/100/1000 Mb/s, 1 Gb/s and 10/100 Mb/s IP (Intellectual Property) cores along with the optional Ethernet AVB Endpoint which are fully-verified designs.  

#####Typical Configuration  
`v6.0` `Vivado2013.4`  

* Physical Interface - RGMII - `ONS20` `ONS45`  

![](https://github.com/MeshSr/wiki/blob/master/images/ip/axi-ethernet/axi-eth-1-20-45-rgmii.png)  

* Physical Interface - SGMII - `ONS30`  
  * Choose a number, e.g. `5`, for `MDIO PHY Address`  
  * Check to `Enable Standard I/O (LVDS) for SGMII instead of a transceiver`  

![](https://github.com/MeshSr/wiki/blob/master/images/ip/axi-ethernet/axi-eth-1-30-sgmii.png)  

* MAC Features  
  * Check to `Enable statistics counters`  
  * Select `32bit` for `Statistics Counter Width`  

![](https://github.com/MeshSr/wiki/blob/master/images/ip/axi-ethernet/axi-eth-2.png)  

* FIFO & Checksum  
  * `4k` memory size for both Rx/Tx FIFO  
  * `No Checksum Offload` for either  

![](https://github.com/MeshSr/wiki/blob/master/images/ip/axi-ethernet/axi-eth-3.png)  

* Networking Timing  

![](https://github.com/MeshSr/wiki/blob/master/images/ip/axi-ethernet/axi-eth-4.png)  

* Shared Logic  
  * Select `Include Shared Logic in Core` for the 1st 1G port.  
  * Select `No Shared Logic in Core` for the remaining 3 1G ports.  

![](https://github.com/MeshSr/wiki/blob/master/images/ip/axi-ethernet/axi-eth-5-1-shared.png)  
![](https://github.com/MeshSr/wiki/blob/master/images/ip/axi-ethernet/axi-eth-5-2-nonshared.png)  
