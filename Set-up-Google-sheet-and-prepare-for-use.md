This procedure set up a Google sheet and prepare it for access from the PBMonitor application. It uses OAuth 2.0, which means that you have to accept the PBMonitor changing spreadsheets. However, username and password are not exchanged.

### The spreadsheet
Log in to google and open google drive to create a spreadsheet. Then on the first worksheet fill in the cells as follows:
Set cell A1 to 'Time', B1 to 'Start', C1 to 'LowPower', D1 to 'HighPower', E1 to 'Stop'
Set cells A2 through E2 to 0.

Get  the spreadsheet key, and paste it into the file PBMonitor.config, as the attribute gsheetkey in section [Google]. The spreadsheet key is in the URL of the spreadsheet, like shown here: https://docs.google.com/spreadsheets/d/THE_SPREADSHEET_KEY/edit#gid=0

### Server side setup for OAuth 2.0
Logged in as the google user owning the spreadsheet, open https://code.google.com/apis/console
You may have to push the “Create Project” button if it is the first time you use the API console
Select ‘APIs & auth’ then ‘Credentials’
Push the ‘Create New Client ID’

You will see this:
![](Images/OAUTH2FirstCreateClientId.jpg)

Select ‘Installed Application’ radio button
Then ‘Configure content screen’

Which will bring you to:
![](Images/OAuth2ConsentScreen.jpg)

Fill in ‘EMAIL ADDRESS’ with your e-mail address
Fill in ‘PRODUCT NAME’ with ‘PBMonitor’
Then push ‘save’

Then back to this screen:
![](Images/OAUTH2CreateClientId.jpg)

Select ‘Installed application’ under APPLICATION TYPE and ‘Other’ under INSTALLED APPLICATION TYPE
Then push ‘Create Client ID’
You will then e redirected to the  “Client ID for native application” screen where the ‘Client ID’, the ‘Client secret’ and two ‘Redirect URIs’ are displayed, see below:

![](Images/OAuth2ClientID.jpg)

Copy and paste the following into the PBMonitor.config in the [Google] section: The clientid, clientsecret and the redirecturi. For the redirecturi only one of the URI's are used, it should be the one starting with urn:

### Client side setup for OAuth 2.0
Run the GenerateTokens.py on the Raspberry. (python GenerateTokens.py).
It will generate a URL that you should copy/paste into a web browser, where you are logged in as the user owning the spreadsheet. 
You will be asked to allow PBMonitor access. When you accept, you are redirected to a page displaying a key code.    
Copy/paste the key code back to GenerateTokens.py that is waiting for your input, and press return.
The GenerateTokens.py will now have acquired a refresh token and written it to the PBMonitor.config file. It is the refreshtoken attribute, DO NOT CHANGE THIS VALUE afterwards.
The refresh token never expire, it is used for obtaining a session token which allow access to the spreadsheet, but expires within a short time.
You can revoke the refresh token manually at https://security.google.com/settings/security/permissions


 
 