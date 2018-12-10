If you are off the Dow network and are trying to connect to an Azure SQL Database, you will be blocked by the Azure database firewall. To resolve this, you will need to use a full-tunnel VPN connection. This will utilize Express Route for your connection. (We should not add IP addresses in the Azure portal.) 
## Full Tunnel VPN connection 

_Note that this is not supported by the GSD._

- Open the Cisco AnyConnect VPN client.  

- If your VPN hostname is grayed out, do the following:

  - Preferences/Advanced Config (cog icon in lower left of the VPN client)

  - Select VPN on the left

  - Select the Preferences tab

  - _Disable_ "Enable automatic VPN server selection"

- Append `/tunnelall` to the VPN address

  _[Add screenshot here...]_
 
- Connect to the VPN as you normally would. 
