###Intro  
The NIC (Network Interface Card) reference design provides a set of board-specific projects.  
This design sets up a Linux host on the board with all the GE ports as its NICs, by implementing a PHY-MAC-DMA sequence.    

_Demo runs at **Linux** level._  

###Project List  
| Board | Project |
| ----- | ------- |
|ONetSwitch20|[ons20-app11-ref_nic](https://github.com/MeshSr/onetswitch20/tree/master/ons20-app11-ref_nic)|
|ONetSwitch30|[ons30-app11-ref_nic](https://github.com/MeshSr/onetswitch30/tree/master/ons30-app11-ref_nic)|
|ONetSwitch45|[ons45-app11-ref_nic](https://github.com/MeshSr/onetswitch45/tree/master/ons45-app11-ref_nic)|

###Pre-Built Images  
* For quick start demo.  

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| boot.bin     |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| devicetree   |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| kernel       |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| rootfs (EXT) |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| sw-lib       | `N/A` | `N/A` | `N/A` |
| sw-app       | `N/A` | `N/A` | `N/A` |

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
