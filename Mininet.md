This page discusses how to configure a Mininet virtual switch to use Elbrys' ODL-S as its OpenFlow controller.

1. You will need an ODL-S account. You can create one for free by signing up here: https://sdn-developer.elbrys.com
1. On your ODL-S dashboard (https://sdn-developer.elbrys.com) you will need to select and start your ODL controller.  Once started you will see IP address, OpenFlow port and REST port for your instance of ODL.
1. Install Mininet virtual machine image for VirtualBox
    1. [Download Mininet Virtual Machine for Virtualbox](https://github.com/mininet/mininet/wiki/Mininet-VM-Images)
1. Add Host-only adapter to Mininet VM image (so you can SSH into the Mininet VM) - we assume this is adapter 2 (eth1 in Mininet).

    1.![Mininet adapter 2 setup](https://github.com/Elbrys/ODL-S/blob/master/images/mininet-vm-adapter2.png)
1. Add a second NAT adapter to Mininet VM image (so you can configure the Mininet switch to communicate with internet) - we assume this is adapter 3 (eth2 in Mininet).
    1.![Mininet adapter 3 setup](https://github.com/Elbrys/ODL-S/blob/master/images/mininet-vm-adapter3.png)
1. Start Mininet virtual machine
1. Login to Mininet virtual machine (default user id: mininet, default password: mininet)
1. In Mininet, ensure all of its network interfaces have IP addresses
    1. `ifconfig -a`
    1. For each network interface that does not have an IP address, run dhclient on it
        1.  `sudo dhclient eth1`
        1.  `sudo dhclient eth2`
1. Collect information about your Mininet environment so you can register your Mininet switch with ODL-S
    1.  In Mininet, print the route table and in the output, on the line with a destination of 'default' collect the IP Address for Gateway (call this **GW-IP**) and the Interface (call this **GW-IFACE**).  In the example below the GW-IP is 10.0.2.2 and the GW-IFACE is eth0.
        1. `route`
        1. ![Mininet route Command Output](https://github.com/Elbrys/ODL-S/blob/master/images/mininet-route.png)
    1.  In Mininet, output the configuration of the GW-IFACE using ifconfig.  In this output obtain the Mask (call this **GW-MASK**).  In the example GW-MASK is 255.255.255.0.
        1. `ifconfig`
        1. ![Mininet ifconfig Command Output](https://github.com/Elbrys/ODL-S/blob/master/images/mininet-ifconfig.png)
    1.  In Mininet, obtain the MAC address for GW-IP using arp command (call this **GW-MAC**).  In the example below our GW-IP is 10.0.2.2 and the result from the arp command for this is 52:54:00:12:35:02
        1. `arp -a 10.0.2.2`
        1. ![Mininet arp Command Output](https://github.com/Elbrys/ODL-S/blob/master/images/mininet-arp.png)
1. In Mininet, obtain the FirstSdnApp python applications
    1. git clone https://github.com/Elbrys/FirstSdnApp.git
1. In Mininet, run the FirstSdnAppSwitch.py to create a Mininet switch and set ODL-S as its OpenFlow controller.
    1. cd FirstSdnApp
    1. `sudo python FirstSdnAppSwitch.py --id MYAPPID --server ODLSIP --port ODLSOPENFLOWPORT`
         1.  Where MYAPPID is your Application Id from the ODL-S dashboard (https://sdn-developer.elbrys.com)
         1.  Where ODLSIP is your Controller IP address from the ODL-S dashboard (https://sdn-developer.elbrys.com)
         1.  Where ODLSOPENFLOWPORT is your Controller OpenFlow Port from the ODL-S dashboard (https://sdn-developer.elbrys.com)
         1.  Notice that FirstSdnAppSwitch.py has output some information about the switch that you will need to add it to your ODL-S dashboard.  Here you will find **LOCAL-IP**, **LOCAL-MAC** and **DPID**.  In the example above the LOCAL-IP is 10.0.2.15, LOCAL-MAC is 4e:59:61:94:10:ee and DPID is 4e59619410ee.
         1.  At `mininet>` prompt enter the command: ports.  This will output the port numbers for Mininet switch.  One of these is the WAN port, one is the LOCAL port and the rest are the ports to which end-user devices are connected.  If you followed the steps above then the port number next to 'eth2' is the WAN port (call this **WAN-PORT**).  The LOCAL port will be next to 'lo', and may be ignored.  The remaining port numbers are for end-user devices (call these **PORTS**).  In the example the WAN-PORT is 1 and PORTS is 2.  If there had been another end-user port (say 3) then PORTS would have been 2,3.
              1. `ports`
              1. ![Mininet FirstSdnAppSwitch.py Command Output](https://github.com/Elbrys/ODL-S/blob/master/images/mininet-ports.png)
1. On ODL-S dashboard (sdn-developer.elbrys.com), you need to add the switch in the ODL-S dashboard (if you already added the mininet device then you do not need to add it again, just double check the values and then 'Reconnect Device' in ODL-S dashboard).
    1. On the Devices table click Add Device
    1. Enter the values you collected above as defined in following table, when complete click save.

| ODL-S Add Device Field        | Value To Enter           |
| ----------------------------- |--------------------------|
| Friendly Name                 | Enter a string that will mean something to you.  (e.g. MyMininetSwitch)|
| Local IPv4 Address            | **LOCAL-IP** |
| Local MAC                     | **LOCAL-MAC** |
| Gateway IP Address            | **GW-IP** |
| Gateway Mask                  | **GW-MASK** |
| Gateway MAC                   | **GW-MAC** |
| PORTS                         | **PORTS** |
| WAN PORT                      | **WAN-PORT** |
| Datapath Id                   | **DPID** |


1. On ODL-S dashboard, hit your browser's 'refresh' button.  The switch you just added (or reconnected) should be green and when you click on it, it should have a status of 'connected'.  
    1.![ODL-S With Switch Added](https://github.com/Elbrys/ODL-S/blob/master/images/odls-deviceadded.png)
1. Your SDN Switch is connected to ODL-S, in the future when you break the connection between the switch and ODL-S (via power down of switch, or network disconnect) you will only need to start the switch and then go to ODL-S and click 'Reconnect Device'.
1. Test your switch with ODL-S by trying out each application in the ODL-S Sample Applications Github repository.  Do this sequentially as they increase in complexity the OpenFlow features they exercise on your switch.
    1. You will need 'git' installed on your software development machine (your laptop/pc)
    1. Clone the ODL-S Sample Applications Github repository
        1. `git clone https://github.com/Elbrys/ODL-S-Sample-Apps.git`
    1. Change directories into ODL-S-Sample-Apps
    1. Execute each application in turn
        1. `python app1.py --id <your ODL-S app id> --secret <your ODL-S app secret> --switch <your switch's dpid or vnet id> --server <IP address of your ODL-S> --port <REST port of your ODL-S>`
            1. You can obtain your ODL-S app id, secret, ip address, REST port and switch id from your ODL-S dashboard:  http://sdn-developer.elbrys.com/ 
1. Once you have run the test applications you can now write an SDN Application to target this switch (remember the **DPID** because you will need this when your write/run your SDN application).