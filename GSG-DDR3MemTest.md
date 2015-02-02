###Intro  
This project set is for ONetSwitch30 DDR3 on Zynq PL side only, implementing an example design to show the write/read process.

_Demo runs at **u-boot** level._  

###Project List  
| Board | Project |
| ----- | ------- |
|ONetSwitch20|`N/A`|
|ONetSwitch30|[ons30-gsg-5-mddr_test](https://github.com/MeshSr/onetswitch30/tree/master/ons30-gsg-5-mddr_test)|
|ONetSwitch45|`N/A`|

###Pre-Built Images  
* For quick start demo.  

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| boot.bin     | `N/A` |[`Download`](https://github.com/MeshSr/onetswitch30/blob/master/ons30-gsg-5-mddr_test/ready-to-download/boot.bin) | `N/A` |
| devicetree   | `N/A` | `N/A` | `N/A` |
| kernel       | `N/A` | `N/A` | `N/A` |
| rootfs (FAT) | `N/A` | `N/A` | `N/A` |
| sw-lib       | `N/A` | `N/A` | `N/A` |
| sw-app       | `N/A` | `N/A` | `N/A` |

* For image assembling.

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| system.bit   | `N/A` |[`Download`](https://github.com/MeshSr/onetswitch30/blob/master/ons30-gsg-5-mddr_test/ready-to-download/res/onetswitch_top.bit) | `N/A` |
| fsbl         | `N/A` |[`Download`](https://github.com/MeshSr/common-bin/blob/master/fsbl/fsbl-ons30.elf) | `N/A` |
| u-boot (FAT) | `N/A` |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons30-ram.elf) | `N/A` |
| u-boot (EXT) | `N/A` |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons30-ext.elf) | `N/A` |
| rootfs (EXT) | `N/A` | `N/A` | `N/A` |

###Design Target  
1. Check the calibration-done signal for PL DDR3.  
2. Write/read the DDR3 using u-boot commands.  

###Block Diagram  

![](https://github.com/myazzurro/meshsr-wiki/blob/master/images/img-wiki-spacer.png)  

###Design Outline  
1.  

###Demo  
* Prepare the images in SD/TF card, or download the pre-built ones.

```  
*** example ***


```  
