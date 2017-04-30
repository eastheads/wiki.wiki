Sometimes it is advisible to change default ISP specified router settings for the Nameservers. For reasons for additional security features and possible speed gains public DNS servers are preferred in-lieu of ISP's DNS entries.
![DNS Settings](https://github.com/eastheads/wiki/blob/master/DNSSetting.png)
In the image above the router (running ASUS-Merlin custom firmware) DNS entries were set to OpenDNS servers run by Cisco for the TLD queries. OpenDNS provides pre-configured DNS filters which provides some advanced filtering capabilities for the content which will be made available on your home network. 
![OpenDNS](https://github.com/eastheads/wiki/blob/master/OpenDNS.png)
Here is the custom filter settings for OpenDNS Web content filtering. One can set varying level of content blocking filter to protect children at home from harmful and objectionable content.By making this setting at router level all the devices in home are protected though it is possible to set the DNS for individual device also.
 
Common public DNS 
***

--- | --- | ---
OpenDNS  | 208.67.222.222 / 208.67.220.220|
Google   | 8.8.8.8/8.8.4.4|
Comodo   | 8.26.56.26/8.20.247.20|
Comprehensive List - [Public DNS](https://www.lifewire.com/free-and-public-dns-servers-2626062)