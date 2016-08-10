###Overview
ONetSwitch30 is a Quad Gigabit Ethernet Ports SBC based on [Xilinx XC7Z030](http://www.xilinx.com/support/documentation/data_sheets/ds190-Zynq-7000-Overview.pdf), which combines the software programmability of ARM processors with the hardware programmability of FPGAs. With a FPGA programmable accelerator, five Gigabit Ethernet ports, Up to 3GB DDR3 DRAM, SATA connector, and Mini PCIe Slot for WLAN Card or SSD Card. 


###Features  
* General
  * Main Silicon _XC7Z030-2SBG485_
  * Power Supply _DC 12V_
  * Primary Config. _TF card_
  * Auxiliary Config. _QSPI flash/JTAG_
* Processing System
  * Processor _Dual ARM Cortex-A9@800MHz_
  * Cache _(L1)32KB Inst. + 32KB Data per core; (L2)512KB; (OCM)256KB_
  * DRAM _DDR3 1GBytes_
  * Flash _Quad SPI flash 256Mb_
  * DMA _8 channel (4 for Programmable Logic)_
  * Ethernet _1x GE RJ45_
  * Peripherals _USB / USB-UART / USB JTAG / TF card_
* Programmable Logic
  * FPGA Logic _125K LCs, Kintex-7, ~1.9M ASIC gates_
  * Host I/F _AMBA AXI4 interconnect, max 100Gbps between PS-PL_
  * DRAM _DDR3 2GBytes_
  * Ethernet _4x GE RJ45_
  * Peripherals _2x PMOD_
  * User IO _user LEDs/push buttons/DIP switch_
  * Extension _mini PCIe for wireless NIC or SSD_

###Block Diagram  

![](https://github.com/MeshSr/wiki/blob/master/images/ons30-hw-block.png)  

###Board Layout  

![](https://github.com/MeshSr/wiki/blob/master/images/ons30-hw-layout-1.png)  

![](https://github.com/MeshSr/wiki/blob/master/images/ons30-hw-layout-2.png)  

###Specification
For details of the board hardware, please download the [ONetSwitch30 Hardware User Guide](https://github.com/MeshSr/wiki/blob/master/doc/msr-ons30-hwug.pdf).
