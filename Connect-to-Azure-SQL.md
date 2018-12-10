## Network requirements

In order to connect to Dow's Azure SQL databases, you need to either be on the Dow network, or connect with a [Full Tunnel VPN using Cisco AnyConnect](Full-Tunnel-VPN). 

If using VPN, after the VPN connects, you will likely need to authenticate your workstation against the Dow web proxies. Go to an external HTTP website (such as http://bing.com/) and make sure it loads properly.

## Authentication

Use Azure AD credentials when working with Azure SQL databases. Your Dow user ID must be granted access to the database first.

### Connecting via SQL Server Management Studio (SSMS)

Make sure you have at least SSMS 2016 installed. Get the latest version here:  https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms 

- Set **Authentication** to:

  - **Active Directory - Integrated** if you are logged into your workstation with a Dow User ID 
  
  - Otherwise use **Active Directory - Universal with MFA**

- **Specify the database name** prior to connecting

  _Note: This is required when you're configured as a "database contained user" instead of with server level access. This is the recommended way to setup database access._

  - In the connection window, go to "Options >>" and type/paste the database name under "Connect to database". 

