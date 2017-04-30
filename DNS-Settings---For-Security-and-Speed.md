Sometimes it is advisible to change default ISP specified router settings for the Nameservers. For reasons for additional security features and possible speed gains public DNS servers are preferred in-lieu of ISP's DNS entries.
![DNS Settings](https://github.com/eastheads/wiki/blob/master/DNSSetting.png)
In the image above the router (running ASUS-Merlin custom firmware) DNS entries were set to OpenDNS servers run by Cisco for the TLD queries. OpenDNS provides pre-configured DNS filters which provides some advanced filtering capabilities for the content which will be made available on your home network. 
![OpenDNS](https://github.com/eastheads/wiki/blob/master/OpenDNS.png)
Here is the custom filter settings for OpenDNS Web content filtering. One can set varying level of content blocking filter to protect children at home from harmful and objectionable content.By making this setting at router level all the devices in home are protected though it is possible to set the DNS for individual device also.
*** 
Common public DNS 
***
* OpenDNS  -  208.67.222.222 / 208.67.220.220
* Google - 8.8.8.8/8.8.4.4
* Comodo - 8.26.56.26/8.20.247.20

Comprehensive List - [Public DNS](https://www.lifewire.com/free-and-public-dns-servers-2626062)
***
How to set custom DNS server in router
***
1. Login to your router's admin page (usually 192.168.1.1 0r 192.168.1.0). Some ISP provided router will have the administration URL printed at the under belly.
2. Look for WAN --> WAN DNS Settings 
3. Replace the address in the DNS Server 1, 2 and 3 with which ever public DNS which you like to use.
4. Optionally, go to DNS provider's website and make additional settings (see OpenDNS configuration page above). While some of the services like Comodo and OpenDNS provides you with content filters others like Google are purely for faster performance and provides no content filtering.

***
Choosing the fastest DNS server
***

When speed and reliability is the prime motivation for switching to public DNS one can benchmark the best using publicly available tools (like NameBench or https://www.grc.com/dns/benchmark.htm)
![NameBench](https://github.com/eastheads/wiki/blob/master/NameBench.png)

Such tools will run DNS tests against different resolvers and list out performance metrics and recommendation. You could then make a measured choice of Nameserver.

![NameBench Recommendation](https://github.com/eastheads/wiki/blob/master/Namebench-results.png)

***
Note that changing the DNS server do not disable the ISPs ability to log your browsing activity and sell it (as made legal recently).Additionally with public DNS (like google) you are giving away your internet habit history to another third party. 
Some of the public DNS services like OpenDNS have provided an option to not log your DNS looks ups. But considering the web content filtering capability and possible speed gains this may be a fair tradeoff. Nothing worse than constantly worrying about kids landing in porn,drug or propaganda sites inadvertently. 

***
DNSCrypt and DNSSec
***
For more paranoid internet users, DNSSec and DNSCrypt offer some consolation. While DNSSec validates the the authenticity of DNS lookup responses (think of phishing, hijack your domain lookup and present you with a fake site) DNSCrypt encrypt the traffic (like HTTPS), preventing spoofing. 
Problem is not all servers implement either or both - for instance, google public DNS enforce DNSSec but not DNSCrypt while OpenDNS do vice versa. 
You can force DNSSec/DNSCrypt at your network by using a router flashed with open source firmware such as DD-WRT or Tomato. Am running Asus-Merlin custom firmware on the router and have DNSCrypt enabled. Optionally you can download DNSCrypt from [encrypt.org](https://dnscrypt.org) on mac/windows and force encryption.

***
Some other useful settings one should do to childproof home network
***

Google/Bing has an option to restrict porn and other objectionable material/images when returning the search results. Likewise Youtube can present kids with all kinds of damaging videos if not restricted.  You can turn safesearch 'on' google results and turn restricted mode 'on' for youtube for all browsers on each device.

Alternatively, for network-wide setting use the dnsmasq on the router (DD-WRT/Merlin) and edit the .conf files to add the safesearch redirect.

`216.239.38.120 forcesafesearch.google.com`  -- this will force the safe search on all google searches

If access to router configuration is restricted, you can do this on each device where you need restriction by editing the host file and adding the respective directives. A good guide on how to do this is here - 
[Enforcing Google SafeSearch, YouTube, and Bing](https://support.opendns.com/hc/en-us/articles/227986807-How-to-Enforcing-Google-SafeSearch-YouTube-and-Bing)

![Google SafeSearch](https://github.com/eastheads/wiki/blob/master/Childproof1.png)

See the SafeSeacrh On at the right top corner.

![Youtube Restricted Mode](https://github.com/eastheads/wiki/blob/master/Childproof2.png)

Restricted Mode 'On' for Youtube

***
Browser Extensions , Ad-Blockers
***
One fun thing to do with flashed router is to install network-wide Ad-Blockers. I have AB-Solution (ad-blocker) installed on router and it eliminated tonnes of annoying popups and ads in every single page on all devices and browsers. This even have white listing option so some of the useful offenders like evite can be white-listed. 

Running extensions like HTTPEverywhere and ADBlock Plus are very useful and even essential for security and privacy.



