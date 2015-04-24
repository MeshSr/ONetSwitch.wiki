###Intro  
This project set shows the basic interconnection among the PHYs and the MACs, verifies the Zynq PL Ethernet ports as a most important feature on an ONetSwitch.

_Demo runs at **u-boot** level._  

###Project List  
| Board | Project |
| ----- | ------- |
|ONetSwitch20|[ons20-gsg-2-4x_loopmac](https://github.com/MeshSr/onetswitch20/tree/master/ons20-gsg-2-4x_loopmac)|
|ONetSwitch30|[ons30-gsg-3-4x_loopmac](https://github.com/MeshSr/onetswitch30/tree/master/ons30-gsg-3-4x_loopmac)|
|ONetSwitch45|[ons45-gsg-3-4x_loopmac](https://github.com/MeshSr/onetswitch45/tree/master/ons45-gsg-3-4x_loopmac)|

###Pre-Built Images  
* For quick start demo.  

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| boot.bin     |[`Download`](https://github.com/MeshSr/onetswitch20/blob/master/ons20-gsg-2-4x_loopmac/ready-to-download/boot.bin) |[`Download`](https://github.com/MeshSr/onetswitch30/blob/master/ons30-gsg-3-4x_loopmac/ready-to-download/boot.bin) |[`Download`](https://github.com/MeshSr/onetswitch45/blob/master/ons45-gsg-3-4x_loopmac/ready-to-download/boot.bin) |
| devicetree   | `N/A` | `N/A` | `N/A` |
| kernel       | `N/A` | `N/A` | `N/A` |
| rootfs (FAT) | `N/A` | `N/A` | `N/A` |
| sw-lib       | `N/A` | `N/A` | `N/A` |
| sw-app       | `N/A` | `N/A` | `N/A` |

* For image assembling.

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| system.bit   |[`Download`](https://github.com/MeshSr/onetswitch20/blob/master/ons20-gsg-2-4x_loopmac/ready-to-download/res/onetswitch_top.bit) |[`Download`](https://github.com/MeshSr/onetswitch30/blob/master/ons30-gsg-3-4x_loopmac/ready-to-download/res/onetswitch_top.bit) |[`Download`](https://github.com/MeshSr/onetswitch45/blob/master/ons45-gsg-3-4x_loopmac/ready-to-download/res/onetswitch_top.bit) |
| fsbl         |[`Download`](https://github.com/MeshSr/common-bin/blob/master/fsbl/fsbl-ons20.elf) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/fsbl/fsbl-ons30.elf) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/fsbl/fsbl-ons45.elf) |
| u-boot (FAT) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons20-ram.elf) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons30-ram.elf) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons45-ram.elf) |
| u-boot (EXT) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons20-ext.elf) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons30-ext.elf) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons45-ext.elf) |
| rootfs (EXT) | `N/A` | `N/A` | `N/A` |

* Additional init./config. script.

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| script       | `N/A` |[`Download`](https://github.com/MeshSr/onetswitch30/blob/master/ons30-gsg-3-4x_loopmac/ready-to-download/res/vsc8574-setup.tcl) |[`Download`](https://github.com/MeshSr/onetswitch45/blob/master/ons45-gsg-3-4x_loopmac/ready-to-download/res/bcm5464_delay_mode.tcl) |

###Target  
1. Use Xilinx AXI Ethernet IP for network applications, as the MACs (and internal PHYs in SGMII mode).
2. Connect the MACs (and the internal PHY) to the external PHYs, which are managed by the MDIO.  
3. Setup and test the loops at the AXI-Stream interface of AXI Ethernet IP.

###Block Diagram  

![](https://github.com/myazzurro/meshsr-wiki/blob/master/images/img-wiki-spacer.png)  

###Design Outline  
1. Create a simple ZYNQ7 Processing System following the board specific [guide](#).  
2. Add 1x AXI Ethernet IP with the _Shared Logic_, which instantiates the quad PLL, the MMCM, and the IDELAYCTRL. Add another 3x AXI Ethernet without the _Shared Logic_.  
3. Instantiate Use the AXI GP for the Zynq PS to manage all the AXI ETH (MAC).  
4.

###Demo  
* Prepare the images in SD/TF card, or download the pre-built ones.

```  
*** example ***


```  
