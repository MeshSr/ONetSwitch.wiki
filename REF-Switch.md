###Intro  
The switch reference design provides a set of board-specific projects.  
This design implements a traditional Layer-2 switch at Zynq PL, running without Linux while status can be monitored by u-boot.  

_Demo runs at **u-boot** level._  

###Project List  
| Board | Project |
| ----- | ------- |
|ONetSwitch20|[ons20-app21-ref_switch](https://github.com/MeshSr/onetswitch20/tree/master/ons20-app21-ref_switch)|
|ONetSwitch30|[ons30-app21-ref_switch](https://github.com/MeshSr/onetswitch30/tree/master/ons30-app21-ref_switch)|
|ONetSwitch45|[ons45-app21-ref_switch](https://github.com/MeshSr/onetswitch45/tree/master/ons45-app21-ref_switch)|

###Pre-Built Images  
* For quick start demo.  

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| boot.bin     |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| devicetree   | `N/A` | `N/A` | `N/A` |
| kernel       | `N/A` | `N/A` | `N/A` |
| rootfs (EXT) | `N/A` | `N/A` | `N/A` |
| sw-lib       | `N/A` | `N/A` | `N/A` |
| sw-app       | `N/A` | `N/A` | `N/A` |

* For image assembling.

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| system.bit   |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| fsbl         |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| u-boot (FAT) |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| u-boot (EXT) |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| rootfs (FAT) | `N/A` | `N/A` | `N/A` |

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
