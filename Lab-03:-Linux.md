The first step was to configure the network of my linux box using `nmtui`.
The configuration was set as:\
* IP address and netmask in CIDR - 10.0.5.3/24
* Default Gateway - 10.0.5.2 (the address for fw01)
* DNS - 10.0.5.5 (the address for ad02)
* Search Domain - galen.local
* Hostname - galen-dhcp01

The next step was to add a privileged user\
In Linux this is done using `adduser` and `usermod`\
To create the user: `useradd galen`\
To make the user privileged it must be added to the wheel group: `usermod -aG wheel galen`\
Now I have user _galen_ with sudo privileges

After signing out of root and signing back in using _galen_ user, I will test network connectivity.\
Checking LAN connectivity:
* Using the `ping` command I will ping each system in my LAN
* After getting a response from all machines I can concur my LAN is working.

Checking WAN connectivity:
* To check for WAN connectivity I will use ping again, but this time I am pining for something outside of my LAN, such as 8.8.8.8.
* After getting a successful response back I know WAN connectivity works


Now I will setup a DNS record on ad02 for dhcp01.\
Using the DNS Manager inside ad02 I created an A record and an associated PTR record for dhcp01.\
I tested this connection by pining dhcp01 using only its hostname from wks01. The ping was successful meaning the DNS record is setup correctly and functioning properly.


Using SSH\
I can access a shell of dhcp01 from wks01 using ssh.
To access my linux machine from any other system on my network I will use `ssh galen@galen-dhcp01`

Useful commands to remember
* `ls -l` shows files in a directory in the long format. Allows to see permissions of a file, when it was created and more.
* `grep` - used to filter the output of a command for a specific word. Will output the entire line that the word is on
* `adduser` and `usermod` - Used to create an account and to assign that user to a group.





