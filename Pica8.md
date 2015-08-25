This page discusses how to configure a Pica8 enabled switch to use Elbrys' ODL-S as its OpenFlow controller.

1. You will need an ODL-S account. You can create one for free by signing up here: https://sdn-developer.elbrys.com
1. On your ODL-S dashboard (https://sdn-developer.elbrys.com) you will need to select and start your ODL controller.  Once started you will see IP address, OpenFlow port and REST port for your instance of ODL.
1. SSH onto the Pica8-enabled switch (or console-in)
1. Collect information about your Pica8-enabled switch so you can register it with ODL-S
    1.  On an endpoint connected to the Pica8-enabled switch, print the route table and in the output, on the line with a destination of 'default' collect the IP Address for Gateway (call this **GW-IP**).
        1. `route`
    1.  On an endpoint connected to the Pica8-enabled switch, obtain the MAC address for GW-IP using arp command (call this **GW-MAC**).  
        1. `arp -a 10.0.2.2`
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
1. Your SDN Switch is connected to ODL-S, in the future when you break the connection between the switch and ODL-S (via power down of switch, or network disconnect) you will only need to start the switch and then go to ODL-S and click 'Reconnect Device'.
1. Test your switch with ODL-S by trying out each application in the ODL-S Sample Applications Github repository.  Do this sequentially as they increase in complexity the OpenFlow features they exercise on your switch.
    1. You will need 'git' installed on your software development machine (your laptop/pc)
    1. Clone the ODL-S Sample Applications Github repository
        1. `git clone https://github.com/Elbrys/ODL-S-Sample-Apps.git`
    1. Change directories into ODL-S-Sample-Apps
    1. Execute each application in turn
        1. `python app1.py --id <your ODL-S app id> --secret <your ODL-S app secret> --switch <your switch's dpid or vnet id>`
            1. You can obtain your ODL-S app id, secret and switch id from your ODL-S dashboard:  http://sdn-developer.elbrys.com/ 
1. Once you have run the test applications you can now write an SDN Application to target this switch (remember the **DPID** because you will need this when your write/run your SDN application).