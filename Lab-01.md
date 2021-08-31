In this lab I have learned a ton about to begin building a small enterprise network. In this lab we had to use a service named vcenter which had allowed us to take control of four different virtual machines, which out of four only two were needed for this lab, the firewall (fw01) and the virtual windows machine(wks01). The first step we had to do was modify the settings for fw01 and wks01 so that they would be able to connect after configurations within the virtual machines. Afterwards we had to power on fw01 and begin to assign the interfaces that were configures and make sure they would match within the firewall, the easy way of identifying if they matched were through each of their MAC addresses


Notes from 8/31
Make sure to always use PowerShell ISE

ping -t is a continuous ping
get-process is the equivalent to task manager
get-member list available properties and functions and methods for a cmdlets
` <= tick is to start the command on a newline
select-object lets you select specific properties
Path helps you identify if you have malicious code or not make sure to run in administrator because if not it wont show you everything
Test-connection = Ping (but for powershell)Test-connection

$to_ping helps create an array of IP addresses

foreach is used to iterate through an array, dictionary, or list
