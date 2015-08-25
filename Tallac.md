This page discusses how to configure a [Tallac WiFi Access point](https://www.tallac.com) to use Elbrys' ODL-S as its OpenFlow controller.  Tallac and Elbrys have partnered and it is much easier to provision a Tallac AP to ODL-S because of this.  You DO NOT need to use 'Add Device' on the ODL-S dashboard to add a Tallac AP.  It will appear/disappear when your application is running/not running.

1. You will need an ODL-S account. You can create one for free by signing up here: https://sdn-developer.elbrys.com
1. On your ODL-S dashboard (https://sdn-developer.elbrys.com) you will need to select and start your ODL controller.  Once started you will see IP address, OpenFlow port and REST port for your instance of ODL.
1. In the [Tallac cloud management GUI](https://cloud.tallac.com) select the Site that you want to connect to ODL-S.
1. In the [Tallac cloud management GUI](https://cloud.tallac.com) on the left side, select 'Configuration', then select 'OpenFlow Settings', then select 'Edit'.
    1. In the 'OpenFlow Settings' configure the following information to connect it with ODL-S:
         1. OpenFlow Controller:  <IP address of your ODL-S server>  Check your ODL-S portal: https://sdn-developer.elbrys.com
         1. Port:  <OpenFlow port of your ODL-S server>  Check your ODL-S portal: https://sdn-developer.elbrys.com
         1. Use a Secure Connection:  *DISABLE* (uncheck)
    1. Select 'Save'.
1. Your Tallac AP is now connected to ODL-S.  You may now write an SDN Application to target this AP.  
    1. Check out our first sdn sample application here:  https://github.com/Elbrys/FirstSdnApp
    1. For a Tallac AP the switch id is the VNET identifier for the VNET you create via the [Tallac cloud management GUI](https://cloud.tallac.com).
         1.  In the [Tallac cloud management GUI](https://cloud.tallac.com) on the left side, near the bottom, select "Developer Docs"
         1.  On the developer docs page, enter your Tallac username and password and select 'Get Token' to obtain a token
         1.  On the developer docs page, select 'Network Services' to see available commands
         1.  Select GET api/service_provider/network_services
         1.  You will be returned a list of the VNETs you have created in Tallac cloud management GUI.  Find the entry for the VNET to which you want to connect your SDN application.

        ```

         {
         "id": 1095,
         "vnet_id": "/virtual-network/1033394176966106949932",
         "venue_id": 158,
         "venue_name": "SDN App Test Site",
         "tenant_id": 186,
         "tenant_org_name": "SDN App Test Customer",
         "nas_id_format": null,
         "ssid": "AlexTest",
         "hidden": false,
         "brokered": false,
         "security": "plain-text",
         "path_id": "1064757635676517032494",
         "bandwidth_cap_up": 0,
         "bandwidth_cap_down": 0
         },

        ```

        1.  In the VNET copy the number (and the number only) from the vnet_id entry and use this as the value for 'switch id' on the example SDN application.  In the example above this would be:  1033394176966106949932
    1. Follow the tutorial on dev.elbrys.com 
    1. When your application is active the Tallac AP will appear on your 'Switches' table in your ODL-S dashboard (sdn-developer.elbrys.com).  When your application is not active the Tallac AP will no longer appear.
1. Test your AP with ODL-S by trying out each application in the ODL-S Sample Applications Github repository.  Do this sequentially as they increase in complexity the OpenFlow features they exercise on your switch.
    1. You will need 'git' installed on your software development machine (your laptop/pc)
    1. Clone the ODL-S Sample Applications Github repository
        1. `git clone https://github.com/Elbrys/ODL-S-Sample-Apps.git`
    1. Change directories into ODL-S-Sample-Apps
    1. Execute each application in turn
        1. `python app1.py --id <your ODL-S app id> --secret <your ODL-S app secret> --switch <your switch's dpid or vnet id> --server <IP address of your ODL-S> --port <REST port of your ODL-S>`
            1. You can obtain your ODL-S app id, secret, ip address, REST port and switch id from your ODL-S dashboard:  http://sdn-developer.elbrys.com/ 
1. Once you have run the test applications you can now write an SDN Application to target this AP (remember the **DPID** (vnet id) because you will need this when your write/run your SDN application).