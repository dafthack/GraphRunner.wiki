# Team Modules

#### Get-TeamsApps
This module enumerates all accessible Teams chat channels and grabs the URLs for installed apps inside each channel.
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
```
```PowerShell
Get-TeamsApps -Tokens $tokens
```


#### Get-TeamsChannels
This module enumerates all accessible teams and their channels that the current user can access.
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
```
```PowerShell
Get-TeamsChannels -Tokens $tokens
```


#### Find-ChannelEmails
This module enumerates all accessible teams and channels looking for any associated channel email addresses.
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
```
```PowerShell
Find-ChannelEmails -Tokens $tokens
```


#### Get-ChannelUsersEnum
This module enumerates a defined channel to see how many people are in the channel and who they are.
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
Channel        - The channel name to enumerate
Teams          - The team name that the channel resides in
```
```PowerShell
Get-ChannelUsersEnum -Tokens $tokens -Channel "ChannelName" -Teams "TeamName"
```


#### Get-ChannelEmail
This module enumerates a defined channel for an email address and sets the sender type to Anyone. If there is no email address, it then creates one and sets the sender type to Anyone.
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
Channel        - The channel name to inspect or modify
Teams          - The team name that the channel resides in
```
```PowerShell
Get-ChannelEmail -Tokens $tokens -Channel "ChannelName" -Teams "TeamName"
```


#### Get-Webhooks
This module enumerates accessible Teams channels looking for webhooks and their configuration details, including webhook URLs when available.
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
```
```PowerShell
Get-Webhooks -Tokens $tokens
```


#### Create-Webhook
This module creates a webhook in a defined channel and provides the URL.
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
Channel        - The channel name to create the webhook in
Teams          - The team name that the channel resides in
Name           - The name you want to call the created webhook
ConnectorType  - The type of connector to use for the webhook (IncomingWebhook, Jira, Jenkins, AzureDevOps)
```
```PowerShell
Create-Webhook -Tokens $tokens -Channel "Channel Name" -Teams "Team Name" -Name "Evil-Hook" -ConnectorType IncomingWebhook
```


#### Send-TeamsMessage
This module sends a message through a Teams webhook without needing authentication.
```
--OPTIONS--
webhookUrl         - The full webhook URL to use for the message
MessagecardFilePath - The path to the JSON message card template you want to send
```
```PowerShell
Send-TeamsMessage -webhookUrl $url -MessagecardFilePath .\message.txt
```
