# GraphRunnerGUI.html

While not as fully featured as the GraphRunner PowerShell script the HTML GUI can be useful in times when you want to visually click through items such as email, Teams messages, SharePoint/OneDrive drives, and more. All it requires is that you have an authenticated access token to the Microsoft Graph API. Each of the functionalities require different permissions so unless your token has been scoped correctly some functions may not work. 

![GraphRunner_Demo_5_GUI](https://github.com/dafthack/GraphRunner/assets/2296229/093081b5-de11-4391-b76f-56c573310ec1)


## Getting Started

Open the GraphRunnerGUI.html file in a web browser. Once opened, input your authenticated access token into the "Access Token" field. After doing so, all functionality in the page will utilize this token during requests to the Microsoft Graph API. It's important to understand that every action against the Microsoft Graph API relies on specific permissions being scoped to the token you have. When in doubt refer to this permissions reference guide: https://learn.microsoft.com/en-us/graph/permissions-reference

The GUI has a "Parse Token" function that will parse your token and display the permissions that are scoped to your token.

![image](https://github.com/dafthack/GraphRunner/assets/2296229/d00abd61-9f29-4b38-98eb-8b35ce878a79)</div>


***


### Custom API Queries

The Custom API Request section gives you a place to make custom requests to the API if you wish. You can use the drop down to select other HTTP methods and can use the text box to insert POST data.

![image](https://github.com/dafthack/GraphRunner/assets/2296229/ff60d8ea-241d-46fd-8394-8a86a0838ab2)


***

### Directory

The directory sections provide the ability to gather users and groups from the directory. The "Export" button will create a text file of the results. Clicking on a group name will display the members of that group below.

![image](https://github.com/dafthack/GraphRunner/assets/2296229/de6c47cd-9cae-4c76-8c05-ae57ed5d2aee)


***

### Email

The "Email Viewer (Current User)" section is where you can load recent messages from the current account as well as search for specific terms. Clicking on a message will load it in an HTML email viewer below the list of emails.

![image](https://github.com/dafthack/GraphRunner/assets/2296229/7cecf156-2765-41d2-8767-7a09c14c37a8)

![image](https://github.com/dafthack/GraphRunner/assets/2296229/2be25b0f-2d2b-4b17-9de4-b8dda775d2ee)

The "Email Viewer (Other Users)" section is where you can read mailboxes that have been shared by other users. Use this in collaboration with the Invoke-GraphOpenInboxFinder module from the GraphRunner.ps1 script to discover mailboxes that have been misconfigured in the tenant to allow other users to access them.

![image](https://github.com/dafthack/GraphRunner/assets/2296229/46d5065c-ef80-4e8e-8d91-aebd5ae72a82)

The "Send Email" section allows you to send emails from the current account including the ability to add attachments.

![image](https://github.com/dafthack/GraphRunner/assets/2296229/b0f33959-e571-4616-b2e4-14effb9b8255)


***

### Teams

The "Teams Chat Viewer (Direct Messages and Group Chat)" loads Teams chat conversations where the user is either DM'ing with someone or part of a group chat. Clicking on the conversation date box will load the recent messages from that chat. While a conversation is selected messages can be sent to that particular conversation through the "Send Message to Teams Chat" text box. 

![image](https://github.com/dafthack/GraphRunner/assets/2296229/e467aed4-9066-4ae9-b253-e3ec1e0ef4b7)

The "Teams Chat Viewer (Org Teams)" can list out the organizational channels the user is a part of.

![image](https://github.com/dafthack/GraphRunner/assets/2296229/ae4b0137-e292-43d9-90a6-5b1b7ef40422)


***

### OneDrive

The "OneDrive My Files" button will load files from the current user's OneDrive file share. Folders can be navigated through and files can be downloaded here.

![image](https://github.com/dafthack/GraphRunner/assets/2296229/a92b1683-7857-4b2f-8fe8-24927306fdca)

The "OneDrive Shared Files" button will load files that have been shared with the user. This is commonly where files sent through Teams messages are located. 

![image](https://github.com/dafthack/GraphRunner/assets/2296229/e14567a3-1609-45aa-b2fc-637510e624fe)


***

### SharePoint

The SharePoint section will load the user's SharePoint documents. 

![image](https://github.com/dafthack/GraphRunner/assets/2296229/a28ca733-84ae-416c-8f69-961d16424404)



