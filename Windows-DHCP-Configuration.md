### Overview
This lab saw us reconfiguring the fs01 server to act as a DHCP server.

### Config
1. Install the DHCP role on the remote FS01 server.
2. Install the DHCP Management feature on the Domain Controller.
3. Use the DHCP manager to create a new scope on the DHCP server.
    > Range: 10.0.5.150 - 10.0.5.175 <br>
    > Default Gateway: 10.0.5.2 <<< Make sure to click "Add" <br>
    > DNS: 10.0.5.6