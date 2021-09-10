## In this lab we had to install DHCP services. In order to begin we had to SSH from Wks01 to DHCP01.

## First

### # *Download PuTTY (https://the.earth.li/~sgtatham/putty/latest/w64/putty.exe)

* When downloaded, set the hostname to dhcp01-joshua and the session as well, then click save, then open

* for elevated command use "sudo" or to keep it permanent "sudo -i"

Now we begin to install the dhcp services via the **sudo yum install dhcp** command

Afterwords we permanently act as a privileged user and had to configure a config file (vi /etc/dhcp/dhcpd.config)