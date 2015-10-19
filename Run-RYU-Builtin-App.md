> Demo using the built-in application from Ryu.  

Hardware - ONetSwitch30  
Software - OFS-SW | OFS-HW  
Controller - Ryu3.23

###Attentions & Tips
1. Download repositories for _common-bin_, _of-ctrl_, and board specific repo, e.g. _onetswitch20_ or _onetswitch30_ or _onetswitch45_.  
2. Use `git clone` to download. DONT copy the code directly from the web page, especially when you want some pieces of Python.  
3. Run the commands from the _repo-root_ directory that stores all the repositories above.  
4. Use `sudo`, this is required when extracting and copying the rootfs.  
5. Use `sync`, to write data buffered in memory out to disk.  
6. Clean up the SD/TF card before use.

```  
*** example ***
user@computer-name:<repo-root>$ tree -L 1
.
├── common-bin
├── linux-meshsr
├── of-ctrl
├── ofs-hw
├── ofs-sw
├── onetswitch20
├── onetswitch30
├── onetswitch45
├── u-boot-meshsr
├── wiki
└── wiki.wiki

```

###OFSwitch: SD-Boot Media
####FAT Partition  
* boot.bin | devicetree.dtb | init.sh | uImage  

`<dir-sd-fat>` is the path to the FAT partition. Typical naming could be /media/user/FAT/.

```  
*** OFS-SW example ***
sudo cp -p common-bin/kernel/uImage <dir-sd-fat>
sudo cp -p onetswitch30/ons30-app51-ref_ofssw/ready-to-download/devicetree.dtb <dir-sd-fat>
sudo cp -p onetswitch30/ons30-app51-ref_ofssw/ready-to-download/init.sh <dir-sd-fat>
sudo cp -p onetswitch30/ons30-app51-ref_ofssw/ready-to-download/boot.bin <dir-sd-fat>
```

```  
*** OFS-HW example ***
sudo cp -p common-bin/kernel/uImage <dir-sd-fat>
sudo cp -p onetswitch30/ons30-app52-ref_ofshw/ready-to-download/devicetree.dtb <dir-sd-fat>
sudo cp -p onetswitch30/ons30-app52-ref_ofshw/ready-to-download/init.sh <dir-sd-fat>
sudo cp -p onetswitch30/ons30-app52-ref_ofshw/ready-to-download/boot.bin <dir-sd-fat>
```

####EXT Partition  
* rootfs  

`<dir-rootfs-tmp>` is a temp folder for the rootfs extraction, e.g. /home/user/temp/.  
`<dir-sd-ext>` is the path to the EXT4 partition. Typical naming could be /media/user/EXT/.

```  
*** example ***
sudo tar xzvf common-bin/rootfs/rootfs_ext4.tar.gz -C <dir-rootfs-tmp>
sudo cp -rp <dir-rootfs-tmp>/rootfs_ext4/* <dir-sd-ext>
```

* lib | ofs

```  
*** OFS-SW example ***
find common-bin/lib -name "lib*" -type f | xargs -i cp {} <dir-sd-ext>/lib/.
sudo cp -rp common-bin/ofs-sw <dir-sd-ext>/root/.
```


```  
*** OFS-HW example ***
find common-bin/lib -name "lib*" -type f | xargs -i cp {} <dir-sd-ext>/lib/.
sudo cp -rp common-bin/ofs-hw <dir-sd-ext>/root/.
```

###IP Settings and Multi-node Scenario  
* Set different _switch_ip_ in each _init.sh_ if multiple nodes are used in the topo  
* Set the controller's port to _controller_ip_ in _init.sh_  

###OFController: Python and Ryu  
####Python and the packages  
We haven't checked **necessity and sufficiency** about the package list below. It works after all.  

```
*** example ***
sudo apt-get install build-essential
sudo apt-get install libxml2-dev
sudo apt-get install libxslt1-dev

sudo apt-get install python-dev
sudo apt-get install python-pip
sudo apt-get install python-eventlet
sudo apt-get install python-routes
sudo apt-get install python-webob
sudo apt-get install python-paramiko
sudo apt-get install python-mysqldb
sudo apt-get install python-gevent
sudo apt-get install curl

sudo pip install --upgrade pip
sudo pip install gevent-websocket
sudo pip install flask
```

####Ryu and its APPs  
* [Optional] Uninstall previous Ryu installation on the machine.  

```  
*** example ***
sudo pip uninstall ryu
### sudo rm -fr /usr/local/bin/ryu*
### sudo rm -fr /usr/local/lib/python2.7/dist-packages/ryu*
```

* Install Ryu and copy the APPs.  

`<dir-ofc-exec>` is the folder that hosts the Ryu controller, e.g. /home/user/ofctrl/.

```  
*** example ***
sudo tar xzvf of-ctrl/ryu/controller/ryu-3.23.tar.gz -C <dir-ofc-exec>
sudo cp -rp of-ctrl/ryu/app/* <dir-ofc-exec>/ryu-3.23/ryu/app/.
cd <dir-ofc-exec>/ryu3.23
sudo python setup.py install
```

###Run simple_switch_13.py  

```  
*** example ***
cd <dir-ofc-exec>/ryu3.23/ryu
ryu-manager --verbose ./app/msr-simple_switch/simple_switch_13.py
```

###Run gui_topology.py  

```  
*** example ***
cd <dir-ofc-exec>/ryu3.23/ryu
ryu-manager --verbose --observe-links ./app/gui_topology/gui_topology.py
### PYTHONPATH=. ../bin/ryu run --observe-links ./app/gui_topology/gui_topology.py
```
