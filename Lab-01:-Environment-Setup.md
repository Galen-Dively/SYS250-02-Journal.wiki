To begin setting up the environment I added a network adapter to my fw01 computer allowing for LAN communication. Using the pfsense wizard I was able to assign WAN to em0 and LAN to em1. Next, I configured each interface with an IP address, the WAN being 10.0.17.102 and the LAN as 10.0.5.2. The Windows machine has been configured to use the LAN instead of WAN for its network interface. Using the account manager I created a local administrator account and added it to the admin group. After configuring both the windows pc and the firewall I can test the connectivity by pinging. The firewall can access the internet and so can the windows PC.


DHCP Config File Template

!!!Always Tab the configs\
network `network id` netmask `subnet mask` {\
 ### Some common configs\
 
 range `last ip address range` `last ip address`\
 option routers `default gateway;       # Default gateway\
 option domain-name-servers `dns ip`;  # DNS server\
 option subnet-mask 'subnet mask'; # Subnet mask\
}\

