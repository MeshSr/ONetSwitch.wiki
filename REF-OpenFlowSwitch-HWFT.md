###Intro  
The OpenFlowSwitch(HWFT, with Hardware Flow Table) reference design provides a set of board-specific projects.  
This design achieves a hardware accelerated OpenFlow switch, using multiple stages of FPGA-implemented hardware flow tables, which are cascaded with software flow tables inside the vSwitch running in the CPU.  

_Demo runs at **Linux** level._  

###Project List  
| Board | Project |
| ----- | ------- |
|ONetSwitch20|[ons20-app52-ref_ofshw](https://github.com/MeshSr/onetswitch20/tree/master/ons20-app52-ref_ofshw)|
|ONetSwitch30|[ons30-app52-ref_ofshw](https://github.com/MeshSr/onetswitch30/tree/master/ons30-app52-ref_ofshw)|
|ONetSwitch45|[ons45-app52-ref_ofshw](https://github.com/MeshSr/onetswitch45/tree/master/ons45-app52-ref_ofshw)|

###Pre-Built Images  
* For quick start demo.  

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| boot.bin     |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| devicetree   |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| kernel       |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| rootfs (EXT) |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| sw-lib       |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| sw-app       |[`Download`](#) |[`Download`](#) |[`Download`](#) |

* For image assembling.

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| system.bit   |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| fsbl         |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| u-boot (FAT) |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| u-boot (EXT) |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| rootfs (FAT) |[`Download`](#) |[`Download`](#) |[`Download`](#) |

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
