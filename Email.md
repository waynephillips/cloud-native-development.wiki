---

# Notice

**Using Basic Auth using the exchange endpoint below for functional accounts is being deprecated by Microsoft and is not supported by ICRM. A more acceptable solution is being worked out with ICRM and the Cloud team.** -elhutchi

https://developer.microsoft.com/en-us/graph/blogs/upcoming-changes-to-exchange-web-services-ews-api-for-office-365/

---

Intro:
------
There are several ways to send email in your application.

1. As the user logged in
2. As a functional account

If you want to send the email as the user logged in, make sure your Azure AD application has the `Mail.Send` delegated permission. https://developer.microsoft.com/en-us/graph/docs/api-reference/v1.0/api/user_sendmail 

If you want to send the email as a Functional Account we have a public exchange endpoint which replaces the legacy Hybrid Connection (CDMCSharedService) approach: 

`https://outlook.office365.com/EWS/Exchange.asmx`

You simply need to pull in the following Nuget packages: `Microsoft.Exchange.WebServices.NETStandard `

`using Microsoft.Exchange.WebServices.Data;`

Here is a simple example (notice that we can save the sent message)

<pre>
        /// <summary>
        /// api/Email
        /// </summary>
        [HttpGet]
        public bool Get()
        {
            string exchangeUrl = "https://outlook.office365.com/EWS/Exchange.asmx";
            bool success = false;
            try
            {
                ExchangeService mailService = new ExchangeService();
                mailService.Url = new Uri(exchangeUrl);
                mailService.Credentials = new NetworkCredential("fuicdmc@dow.com", "PASSWORD");

                EmailMessage message = new EmailMessage(mailService);
                message.Subject = "Test";
                message.Body = new MessageBody("this is a test msg");
                message.From = new Microsoft.Exchange.WebServices.Data.EmailAddress("fuicdmc@dow.com");  
                message.ToRecipients.Add("ntheile2@dow.com");
              
                //Send and save a copy in the Sent Items folder
                message.SendAndSaveCopy();

                success = true;
            }
            catch (Exception ex)
            {
                throw ex;
            }
            return success;
        }
</pre>


Shared Logic
-------------
Prinu added some of this logic to the CDMC shared core lib.

Nuget:

Dow.Cdmc.Shared.Core
----------------------
https://github.com/ChicagoDMC/Dow.Cdmc.Shared.Core.Cloud.Azure/blob/master/src/Shared/Core/Dow.Cdmc.Shared.Core.Cloud.Azure/Email/Email.cs

Config
---------------
https://dow-vsts.visualstudio.com/Market%20Sell/Market%20Sell%20Team/_git/DriversSafety?path=%2Fsrc%2FShared%2FApi%2FDow.DigitalVisit.Shared.ApiFabric%2FWeb.config&version=GBmaster&line=60&lineStyle=plain&lineEnd=61&lineStartColumn=1&lineEndColumn=1

