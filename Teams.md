# Teams

#### Get-TeamsChannels
This module enumerates all accessible teams and the channels a user has access to. 
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
```
```PowerShell
Get-TeamsChannels -Tokens $tokens
```
![image](https://github.com/dafthack/GraphRunner/assets/15052743/353e922e-03c0-4521-94b3-c015755037fc)


#### Find-ChannelEmails
This module enumerates all accessible teams and the channels looking for any email addresses assoicated with them. 
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter

```
```PowerShell
Find-ChannelEmails -Tokens $tokens
```
![image](https://github.com/dafthack/GraphRunner/assets/15052743/299a3242-456e-4d40-bf0e-a7f2037e7037)

#### Get-ChannelUsersEnum
This module enumerates a defined channel to see how many people are in a channel and who they are.
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
Channel        - The channel name to enumerate 
Team           - The team name that the channel resides in
```
```PowerShell
Get-ChannelUsersEnum -Tokens $tokens -Channel "ChannelName" -Teams "TeamName"
```
![image](https://github.com/dafthack/GraphRunner/assets/15052743/e01a730c-03d2-46be-b7f3-a4ab279990e1)



#### Get-ChannelEmail
This module enumerates a defined channel for an email address and sets the sender type to Anyone. If there is no email address create one and sets the sender type to Anyone.
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
Channel        - The channel name to set or create the email address for
Team           - The team name that the channel resides in
```
```PowerShell
Get-ChannelEmail -Tokens $tokens -Channel "ChannelName" -Teams "TeamsName"
```
![image](https://github.com/dafthack/GraphRunner/assets/15052743/334d32a0-15ea-47fa-8c62-9228f1b2b598)

#### Get-Webhooks
This module enumerates all accessible channels looking for any webhooks and their configuration information, including its the url.

```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
```
```PowerShell
Get-Webhooks -Tokens $tokens
```
![image](https://github.com/dafthack/GraphRunner/assets/15052743/1345e562-3ed0-4191-a3ec-7c0812132c2c)

#### Create-Webhook
This module creates a webhook in a defined channel and provides the URL.

```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
Channel        - The channel name to create the webhook in
Team           - The team name that the channel resides in
Name           - The name you want to call the created webhook
ConnectorType  - The the type of connector to use for the webhook (IncomingWebhook, Jira , Jenkins, AzureDevOps)
```
```PowerShell
Create-Webhook -Tokens $tokens -Channel "Channel Name" -Team "TeamsName" -Name "Evil-Hook" -ConnectorType IncomingWebhook
```
<img width="1792" alt="image" src="https://github.com/dafthack/GraphRunner/assets/15052743/2f707392-abb3-4379-ad39-06275fcd674e">

#### Send-TeamsMessage
This module sends a message using Microsoft Team's webhooks, without needing any authentication

```
--OPTIONS--
webhookUrl      - The full webhook url to use to send a message to. e.g. https://acmedomain.webhook.office.com/... Can also pass a $varible containing the url as well.
MessagecardFilePath - The full path to the message template file you want to send.
```
```PowerShell
Send-TeamsMessage -webhookUrl $url -MessagecardFilePath .\message.txt
```
<img width="1258" alt="image" src="https://github.com/dafthack/GraphRunner/assets/15052743/1ca63a00-dfa4-47b1-9ed5-381845c5acb8">
#### Get-TeamsApps
This module enumerates all accessible Teams chat channel and grabs the URL for all installed apps in side each channel.

```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
```
```PowerShell
Get-TeamsApps -Tokens $tokens
```

<img width="1225" alt="image" src="https://github.com/dafthack/GraphRunner/assets/15052743/382ddd8d-837c-431c-9156-8bbf2ab2778b">