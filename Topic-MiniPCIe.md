###Interface  


###LogiCORE IP AXI Bridge for PCI Express  
This core provides an interface between an AXI4 customer user interface and PCI Express using the Xilinx Integrated Block for PCI Express. The AXI Bridge for PCI Express core provides the translation level between the AXI4 embedded system to the PCI Express system. The AXI Bridge for PCI Express core translates the AXI4 memory read or writes to PCIe Transaction Layer Packets (TLP) packets and translates PCIe memory read and write request TLP packets to AXI4 interface commands.  

#####Typical Configuration  

* PCIE: Basics  

![](https://github.com/MeshSr/wiki/blob/master/images/ip/axi-pcie/axi-pcie-1.png)  

* PCIE: Link Config  

![](https://github.com/MeshSr/wiki/blob/master/images/ip/axi-pcie/axi-pcie-2.png)  

* PCIE: ID  

![](https://github.com/MeshSr/wiki/blob/master/images/ip/axi-pcie/axi-pcie-3.png)  

* PCIE: BARS

![](https://github.com/MeshSr/wiki/blob/master/images/ip/axi-pcie/axi-pcie-4.png)  

* PCIE: Misc  

![](https://github.com/MeshSr/wiki/blob/master/images/ip/axi-pcie/axi-pcie-5.png)  

* AXI:BARS  

![](https://github.com/MeshSr/wiki/blob/master/images/ip/axi-pcie/axi-pcie-6.png)  

* AXI:System  

![](https://github.com/MeshSr/wiki/blob/master/images/ip/axi-pcie/axi-pcie-7.png)  

* Shared Logic  

![](https://github.com/MeshSr/wiki/blob/master/images/ip/axi-pcie/axi-pcie-8.png)  

* **Address Base and Range**  

![](https://github.com/MeshSr/wiki/blob/master/images/ip/axi-pcie/axi-pcie-addr.png)  
