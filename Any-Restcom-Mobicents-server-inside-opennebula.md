# Any Restcom/Mobicents server inside opennebula
1. Install and configure opennebula (http://opennebula.org/ or http://dev.opennebula.org/ or http://opennebula.org/documentation/)
Dependencies :  http://archives.opennebula.org/documentation:rel4.4:build_deps
https://www.tutorielsenfolie.com/en/tutorials-11-Install-and-configure-Opennebula.html

2. Create a Template from an image (Debian, ubuntu or Centos, ...) from the marketplace 
![MarketPlace](http://s19.postimg.org/n71buv3tf/marketplace.png)
3. Create a Template :
![CreateTemplate](http://s19.postimg.org/mwttbip77/Createtemplate.png)
You can add the downloading and installation script of the RestComm/Mobicents server you want :
![DownloadRestComm](http://s19.postimg.org/sz1g20dn7/Download_Rest_Comm.png)
4. Instantiate a RestComm Server from the Template
![InstantiateServer_1](http://s19.postimg.org/3vkdi0g0j/Instantiate_Server1.png)
![InstantiateServer_2](http://s19.postimg.org/61j9q98ur/Instantiate_Server.png)
5. PortForwarding:
you can install shorewall and use this opennebula addons: https://github.com/feldsam/one-shorewall-dnsmasq-rules-generator to easily do PortForwarding from the host machine to the VMs (RestComm Server)
![PortForwarding](http://s19.postimg.org/mqkpm65g3/Port_Forwarding.png)


_**RestComm is lead by TeleStax, Inc. and developed collaboratively by a community of individual and enterprise contributors.**_
_**RestComm is licensed under dual license policy. The default license is the Free Open Source GNU Affero GPL v3.0. Alternatively a commercial license can be obtained from Telestax (contact form)**_

