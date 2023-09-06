## pfSense Configuration
### Pre-Config
Before starting the pfSense VM, ensure that the network interfaces are properly configured in vCenter. The interfaces should be configured as follows:

<img width="790" alt="virtual hardware NIC settings" src="https://github.com/wswearingin/SYS-255-Tech-Journal/assets/113275031/f74fb332-5660-4311-94ce-6086db465173">

### Config
**Configure Interfaces:** <br>
Enter the "Assign Interfaces" Menu by typing 1, this menu contains options to create/configure VLANs and assign WAN and LAN interfaces. em0 should be assigned as WAN and em1 LAN. Optional interfaces can also be assigned in this menu if available. Do not configure VLANs.<br>

Configure IP addresses in menu 2. Upstream gateway is 10.0.17.2. <br>
WAN IP = 10.0.17.115/24 <br>
LAN IP = 10.0.5.2/24 <br>

pfSense is complete for now, continue to windows section. <br>

### Web-Config
Navigate to 10.0.5.2 in a browser and login using default credentials. <br>

Hostname = fw01-will <br>
Domain = will.local <br>
Primary DNS = 8.8.8.8 <br>

Block Private Networks from Entering WAN = false <br>

Change password from default. <br>

Under System > Advanced check the option to password protect the console. <br>

### Console Inputs for Rebuild
> 1 <br>
> n <br>
> em0 <br>
> em1 <br>
> y <br>
> 2 <br>
> 1 <br>
> n <br>
> 10.0.17.115 <br>
> 24 <br>
> 10.0.17.2 <br>
> n <br>
> ENTER <br>
> n <br>
> ENTER <br>
> 2 <br>
> 2 <br>
> 10.0.5.2 <br>
> 24 <br>
> ENTER <br>
> ENTER <br>
> n <br>
> n <br>
> ENTER <br>

## Windows Configuration
### Pre-Config
Ensure that the VM's network interface is configured as shown below:<br>

<img width="606" alt="image" src="https://github.com/wswearingin/SYS-255-Tech-Journal/assets/113275031/5c2f3bd9-6c8e-48ed-b0cd-2b4ccc02b276"> <br>

### Config
Default password can be found on Canvas homepage. <br>
Open Powershell prompt as admin and enter the commands below: <br>
> #Gets a password from the user and stores it temporarily as a secure string <br>
> $Password = Read-Host "Enter a Password:" -AsSecureString <br>
> #Creates a user using the password entered <br>
> #Had to use wswearingin-loc instead of first.last because of samaccountname char limit <br>
> New-LocalUser -Name "wswearingin-loc" -FullName 'William Swearingin' -Password $Password -PasswordNeverExpires:$true <br>
> #Adds the new user to the Administrators group <br>
> Add-LocalGroupMember -Group "Administrators" -Member "wswearingin-loc" <br>
> #Renames the computer to wks01-will <br>
> Rename-Computer -NewName "wks01-will" -Force -Restart <br>

The computer will now restart. Once restarted, login as wswearingin-loc and open a new administrator Powershell prompt. <br>
Enter the following commands: <br>
> #Remove champuser from administrators <br>
> Remove-LocalGroupMember -Group "Administrators" -Member "champuser" <br>
> #Find the name of the network interface <br>
> Get-NetAdapter <br>
> #Set IP to 10.0.5.100/24 and Default Gateway to 10.0.5.2 <br>
> New-NetIPAddress -InterfaceAlias [ALIAS] -IPAddress 10.0.5.100 -DefaultGateway 10.0.5.2 <br>
> #Set DNS server address <br>
> Set-DNSClientServerAddress -InterfaceAlias [ALIAS] -ServerAddresses 10.0.5.2 <br>
> #Restart the interface <br>
> Restart-NetAdapter -Name Ethernet0 <br>

The Windows VM should now have access to the network, return to pfSense web-config. <br>



