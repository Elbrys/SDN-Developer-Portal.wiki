This page discusses the general process to configure other vendor's openflow-enabled switches to ODL-S.  This is a general process definition and is intended as guidance.  It is not guaranteed to work with all vendor's switches.  If you have a specific switch vendor you would like supported please send a request to support@elbrys.com

1. You will need an ODL-S account. You can create one for free by signing up here: https://sdn-developer.elbrys.com
1. On your ODL-S dashboard (https://sdn-developer.elbrys.com) you will need to select and start your ODL controller.  Once started you will see IP address, OpenFlow port and REST port for your instance of ODL.
1. On your ODL-S dashboard (https://sdn-developer.elbrys.com) you will need to select and start your ODL controller.  Once started you will see IP address, OpenFlow port and REST port for your instance of ODL.
1. Boot Switch
1. Connect an endpoint to a port on your switch
1. Verify that the endpoint can reach the internet
1. Configure ODL-S as the switch's OpenFlow controller
    1. Provide a network connection from the switch to the internet
    1. Ensure the switch can communicate on port _**ODL-S-Controller-OpenFlow-Port**_ to the internet
    1. Configure the switch's OpenFlow controller settings to point to ODL-S:
        1. IP address:  **_ODL-S-Controller-IP-Address_**
        1. Port: _**ODL-S-Controller-OpenFlow-Port**_
        1. OpenFlow version: 1.0
    1. NOTE: You can find your _**ODL-S-Controller-IP-Address**_ and _**ODL-S-Controller-OpenFlow-Port**_ on your ODL-S dashboard at https://sdn-developer.elbrys.com
1. Ensure the port on which the endpoint is connected is OpenFlow controlled (check switch vendor's docs)
1. Collect information needed for ODL-S to control traffic on your switch
    1. **DPID** - This is the datapath id that the switch reports to the OpenFlow controller.  Check your switch vendor's documentation on how to obtain this.  
    1. **LOCAL-IP** - This is the IP address your switch is using on its wan port to the internet.
    1. **LOCAL-MAC** - This is the MAC address your switch is using on its wan port to the internet.
    1. **GW-IP** - This is the IP address of the gateway that your switch communicates through on the WAN port to get to the internet.
    1. **GW-MAC** - This is the MAC address of the gateway that your switch communicates through on the WAN port to get to the internet.
    1. **GW-MASK** - This is the IP mask defining the subnet on the LAN on which your switch communicates to the gateway.
    1. **PORTS** - This is a list of port numbers (as defined within your switch and used by openflow rules) of the ports to which endpoints connect.  This defines all the ports that will be controlled by ODL-S.  All others will be left 'unmanaged' meaning ODL-S will let traffic pass through them.
    1. **WAN-PORT** - This is one port number (as defined within your switch and used by openflow rules) of the port out which your switch is able to communicate with the gateway.
1. On ODL-S dashboard (https://sdn-developer.elbrys.com), you need to add the switch in the ODL-S dashboard (if you already added the HP device then you do not need to add it again, just double check the values and then 'Reconnect Device' in ODL-S dashboard).
    1. On the Devices table click Add Device (or Edit if you are just double checking the values of existing switch)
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