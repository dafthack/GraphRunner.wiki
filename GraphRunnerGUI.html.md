# GraphRunnerGUI.html

While not as fully featured as the GraphRunner PowerShell script the HTML GUI can be useful in times when you want to visually click through items such as email, Teams messages, SharePoint/OneDrive drives, and more. All it requires is that you have an authenticated access token to the Microsoft Graph API. Each of the functionalities require different permissions so unless your token has been scoped correctly some functions may not work. 

## Usage

Open the GraphRunnerGUI.html file in a web browser. Once opened, input your authenticated access token into the "Access Token" field. After doing so, all functionality in the page will utilize this token during requests to the Microsoft Graph API. It's important to understand that every action against the Microsoft Graph API relies on specific permissions being scoped to the token you have. When in doubt refer to this permissions reference guide: https://learn.microsoft.com/en-us/graph/permissions-reference

The GUI has a "Parse Token" function that will parse your token and display the permissions that are scoped to your token.

![image](https://github.com/dafthack/GraphRunner/assets/2296229/d00abd61-9f29-4b38-98eb-8b35ce878a79)</div>


***


### Custom API Queries

The Custom API Request section gives you a place to make custom requests to the API if you wish. You can use the drop down to select other HTTP methods and can use the text box to insert POST data.

![image](https://github.com/dafthack/GraphRunner/assets/2296229/ff60d8ea-241d-46fd-8394-8a86a0838ab2)


***

### Directory

The directory sections provide the ability to gather users and groups from the directory.

![image](https://github.com/dafthack/GraphRunner/assets/2296229/c96363f5-4560-4e2b-987b-97e6fd1da7b8)

