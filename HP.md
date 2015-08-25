This page discusses how to configure an HP ProCurve/ProVision switch to use Elbrys' ODL-S as its OpenFlow controller.

1. You will need an ODL-S account. You can create one for free by signing up here: https://sdn-developer.elbrys.com
1. On your ODL-S dashboard (https://sdn-developer.elbrys.com) you will need to select and start your ODL controller.  Once started you will see IP address, OpenFlow port and REST port for your instance of ODL.
1. Boot HP Switch
1. Connect one port to the WAN (router) that will be the 'control channel' to the ODL-S OpenFlow controller.
1. Connect another port to the WAN (router) that will be the 'data channel' for data from endpoints to the internet.  Call this **WAN-PORT**.
1. Connect one port to an endpoint device (a test laptop or computer).
1. Connect to HP switch via console connection or SSH
1. In console/ssh session:
    1. Enter the global configuration mode:
         1. `configure`
    1. Define the ODL-S OpenFlow controller:
         1. `openflow controller-id 1 ip _**ODL-S IP Address**_ port _**ODL-S OpenFlow Port**_ controller-interface vlan 1
              1.  _**ODL-S IP Address**_ can be found by going to your ODL-S dashboard (https://sdn-developer.elbrys.com) and finding it in the header of the controller table.  You must have started your controller for it to be present.
              1.  _**ODL-S OpenFlow Port**_ can be found by going to your ODL-S dashboard (https://sdn-developer.elbrys.com) and finding it in the header of the controller table.  You must have started your controller for it to be present.
              1.  NOTE: the controller-id number of '1' may need to be different if you already have controller's defined.
              1.  NOTE: we use port 6634 for insecure connection to ODL-S to avoid setting up certificates and certificate authorities.
              1.  NOTE: we use VLAN 1 as the not-openflow-controlled vlan.  Since the communication to the OpenFlow controller cannot be on an openflow-controlled vlan this will work.  You may want to choose a different vlan (that is not openflow controlled) for your connection to ODL-S.
    1. Define a new OpenFlow instance:
         1. `openflow instance odls`
    1. Define the listen port:
         1. `listen-port` _**ODL-S-OpenFlow-Port**_
              1. _**ODL-S-OpenFlow-Port**_ can be found by going to your ODL-S dashboard (https://sdn-developer.elbrys.com) and finding it in the header of the controller table.  You must have started your controller for it to be present.
    1. Define the VLAN that will be controlled by OpenFlow:
         1. `member vlan 5`
              1.  NOTE: we use vlan 5 for our openflow controlled vlan, you may use a different vlan.
    1. Define the controller to communicate with:
         1. `controller-id 1`
              1.  NOTE: we use controller id 1 because that is what we defined above with the `openflow controller-id...` command.  If you used a different controller id there, then you must use that id here.
    1. Set the OpenFlow version to use:
         1. `version 1.0`
              1.  NOTE: we use OpenFlow 1.0, but you could also use 1.3.
    1. Enable the new openflow instance odls:
         1.  `enable`
    1. Exit from defining openflow instance odls:
         1.  `exit`
    1. Enable openflow:
         1.  `enable`
    1. Exit from configuring openflow:
         1.  `exit`
    1. Define the ports that will be on the OpenFlow controlled VLAN (call these **PORTS**):
         1.  `vlan 5 untagged 5-10`
              1.  NOTE: we are defining vlan 5 because this is the vlan we defined above with `member vlan 5`, if you used something different there then you must use the same vlan here.
              1.  NOTE: we are defining ports 5 through 10 to be OpenFlow controlled, you may want a different set of ports.
              1.  NOTE: the test endpoint connected in an earlier step should be connected to one of these ports, if it is not, move the connection.
              1.  NOTE: the WAN-PORT connected in an earlier step should be connected to one of these ports, if it is not, move the connection.
              1.  NOTE: the control channel, connected in an earlier step, should *not* be connected to one of these ports, if it is, move the connection.
    1. Define the IP addresses for the vlan:
         1.  `vlan 5 ip address 10.2.1.1/24`
    1. Define a name for the vlan:
         1.  `vlan 5 name openflow-ports`
              1. NOTE: we use the name openflow-ports, but you can use whatever you would like.
    1. Commit your changes:
         1.  `write mem`
    1. Validate your changes:
         1.  `show openflow instance odls`
              1.  NOTE: validate the items you configured such as Configured OF Version, instance name, member list vlan, listen port, the controller id and that the connection status of the controller id is 'Connected'.
              1.  NOTE:  Copy down the **DPID**, Datapath ID (you can ignore leading zeros).  You will need this later when we set up this switch in the ODL-S Dashboard.
    1. Obtain the **LOCAL-IP** and **GW-IP** for the switch
         1. `show ip`
              1.  NOTE: On the DEFAULT_VLAN line, obtain the IP Address, this is the LOCAL-IP.
              1.  NOTE: At the top of the information, obtain the IP address for the Default Gateway, this is the GW-IP
    1. Obtain the **LOCAL-MAC** 
        1. `walkmib ifPhysAddress`
             1.  NOTE:  For the interface (port) number to which the switch is connected to WAN (router) collect the MAC address, this is the LOCAL-MAC
    1. Obtain the **GW-MAC**
         1.  `show mac-address`
              1.  NOTE:  For the interface (port) number to which the switch is connected to WAN (router) collect the first MAC address, this is the GW-MAC
1. On ODL-S dashboard (sdn-developer.elbrys.com), you need to add the switch in the ODL-S dashboard (if you already added the HP device then you do not need to add it again, just double check the values and then 'Reconnect Device' in ODL-S dashboard).
    1. On the Devices table click Add Device
    1. Enter the values you collected above as defined in following table, when complete click save.

| ODL-S Add Device Field        | Value To Enter           |
| ----------------------------- |--------------------------|
| Friendly Name                 | Enter a string that will mean something to you.  (e.g. MyHPSwitch)|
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