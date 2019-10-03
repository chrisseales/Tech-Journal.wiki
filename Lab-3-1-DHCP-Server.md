# DHCP Server
* East-Core-Switch is the router for your VLANs. 
* To get DHCP broadcasts from your user VLANs (100, 110, 130, 140), you need to tell the router to forward them to your DHCP server.
* This is done with the "ip helper-address" vlan interface configuration
* On East-Core-Switch, go into the interface configuration for FacStaff VLAN 100 (config t, interface vlan 100)
* Use "ip helper-address" to provide the IP address of the DHCP server
* Repeat steps for each user vlan