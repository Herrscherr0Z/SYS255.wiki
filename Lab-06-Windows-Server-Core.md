In this lab we played around with Windows Server Core with is essentially a command line version that can do everything hat server manager can do.

### Here's the quick command steps and explanation to set it up!

Set network settings to this:

* hostname = AD02-LeonMejia
* Domain = joshua.local (FQDN = AD02.yourdomain.local)
* IP = 10.0.5.6
* netmask = 255.255.255.0
* gateway = 10.0.5.2
* DNS = 127.0.0.1 (or 10.0.5.5)

Type in **Powershell** and then the following commands:

Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

Then run **Get-Command -Module ADDSDeployment** to view the cmdlets

Then prompt the server to a domain controller:

**Install-ADDSDomainController -InstallDns -Credential (Get-Credential YOURDOMAIN\Administrator) -DomainName yourdomain.local -SafeModeAdministratorPassword (ConvertTo-SecureString -AsPlainText "SUPERSECRETPASSWORD" -Force)**

Then press Y or Enter

“Get-credential YOURDOMAIN\Administrator” will popup a box for you to enter your existing Administrator Domain credentials. "ConvertTo-SecureString" will take the plaintext password and convert it to the proper hash to store on Windows.  The password will not be stored after the reboot.


