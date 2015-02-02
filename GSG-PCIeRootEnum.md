###Intro  
This project set sets up a PCIe Root Complex inside the Zynq PL, communicating with an external Wireless NIC as a demo, to show the example PCIe enumeration and the link.  

_Demo runs a **Bare-Metal App.** instead of u-boot after the FPGA programming._  

###Project List  
| Board | Project |
| ----- | ------- |
|ONetSwitch20|`N/A`|
|ONetSwitch30|[ons30-gsg-4-pcie_rc_test](https://github.com/MeshSr/onetswitch30/tree/master/ons30-gsg-4-pcie_rc_test)|
|ONetSwitch45|[ons45-gsg-4-pcie_rc_test](https://github.com/MeshSr/onetswitch45/tree/master/ons45-gsg-4-pcie_rc_test)|

###Pre-Built Images  
* For quick start demo.  

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| boot.bin     | `N/A` |[`Download`](https://github.com/MeshSr/onetswitch30/blob/master/ons30-gsg-4-pcie_rc_test/ready-to-download/boot.bin) |[`Download`](https://github.com/MeshSr/onetswitch45/blob/master/ons45-gsg-4-pcie_rc_test/ready-to-download/boot.bin) |
| devicetree   | `N/A` | `N/A` | `N/A` |
| kernel       | `N/A` | `N/A` | `N/A` |
| rootfs (FAT) | `N/A` | `N/A` | `N/A` |
| sw-lib       | `N/A` | `N/A` | `N/A` |
| sw-app       | `N/A` | `N/A` | `N/A` |

* For image assembling.

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| system.bit   | `N/A` |[`Download`](https://github.com/MeshSr/onetswitch30/blob/master/ons30-gsg-4-pcie_rc_test/ready-to-download/res/onetswitch_top.bit) |[`Download`](https://github.com/MeshSr/onetswitch45/blob/master/ons45-gsg-4-pcie_rc_test/ready-to-download/res/onetswitch_top.bit) |
| fsbl         | `N/A` |[`Download`](https://github.com/MeshSr/common-bin/blob/master/fsbl/fsbl-ons30.elf) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/fsbl/fsbl-ons45.elf) |
| u-boot (FAT) | `N/A` | `N/A` | `N/A` |
| u-boot (EXT) | `N/A` | `N/A` | `N/A` |
| rootfs (EXT) | `N/A` | `N/A` | `N/A` |
| bare-metal   | `N/A` |[`Download`](https://github.com/MeshSr/onetswitch30/blob/master/ons30-gsg-4-pcie_rc_test/ready-to-download/res/pcie_rc_enum.elf) |[`Download`](https://github.com/MeshSr/onetswitch45/blob/master/ons45-gsg-4-pcie_rc_test/ready-to-download/res/pcie_rc_enum.elf) |

###Target  
1.

###Block Diagram  

![](https://github.com/myazzurro/meshsr-wiki/blob/master/images/img-wiki-spacer.png)  

###Design Outline  
1.  

###Demo  
* Prepare the images in SD/TF card, or download the pre-built ones.

```  
*** example ***


```  
