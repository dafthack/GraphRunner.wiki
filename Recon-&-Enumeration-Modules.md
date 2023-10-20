# Recon & Enumeration


#### Invoke-GraphRecon
This module gathers information about the tenant including the primary contact info, directory sync settings, and user settings such as if users have the ability to create apps, create groups, or consent to apps. 
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
PermissionEnum - Enumerates individual permissions for the current user.
```
```PowerShell
Invoke-GraphRecon -Tokens $tokens -PermissionEnum
```

![Untitled](https://www.blackhillsinfosec.com/wp-content/uploads/2023/10/Untitled-4.png)

![Untitled](https://www.blackhillsinfosec.com/wp-content/uploads/2023/10/Untitled-6.png)

![Untitled](https://www.blackhillsinfosec.com/wp-content/uploads/2023/10/Untitled-7.png)



#### Invoke-DumpCAPS
A module to dump conditional access policies from a tenant.
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
ResolveGuids   - Resolve any object ID guids found 
```
```PowerShell
Invoke-DumpCAPS -Tokens $tokens -ResolveGuids
```

![Untitled](https://www.blackhillsinfosec.com/wp-content/uploads/2023/10/Untitled-8.png)


#### Invoke-DumpApps
This module helps identify malicious app registrations. It will dump a list of Azure app registrations from the tenant including permission scopes and users that have consented to the apps. Additionally, it will list external apps that are not owned by the current tenant or by Microsoft's main app tenant. This is a good way to find third-party external apps that users may have consented to. 
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
```
```PowerShell
Invoke-DumpApps -Tokens $tokens
```

![Untitled](https://www.blackhillsinfosec.com/wp-content/uploads/2023/10/Untitled-9.png)

![Untitled](https://www.blackhillsinfosec.com/wp-content/uploads/2023/10/Untitled-10.png)


#### Get-AzureADUsers
Gather the full list of users from the directory.
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
OutFile        - A file to output the results to
```
```PowerShell
Get-AzureADUsers -Tokens $tokens -OutFile users.txt
```

#### Get-SecurityGroups
Create a list of security groups along with their members.
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
```
```PowerShell
Get-SecurityGroups -AccessToken $tokens.access_token
```

![Untitled](https://www.blackhillsinfosec.com/wp-content/uploads/2023/10/Untitled-11.png)


#### Get-UpdatableGroups
Gets groups that may be able to be modified by the current user
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
```
```PowerShell
Get-UpdatableGroups -Tokens $tokens
```

![Untitled](https://www.blackhillsinfosec.com/wp-content/uploads/2023/10/Untitled-14.png)


#### Get-DynamicGroups
Finds dynamic groups and displays membership rules
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
```
```PowerShell
Get-DynamicGroups -Tokens $tokens
```

![Untitled](https://www.blackhillsinfosec.com/wp-content/uploads/2023/10/Untitled-16.png)


#### Get-SharePointSiteURLs
Gets a list of SharePoint site URLs visible to the current user
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
```
```PowerShell
Get-SharePointSiteURLs -Tokens $tokens
```

![Untitled](https://www.blackhillsinfosec.com/wp-content/uploads/2023/10/Untitled-17.png)


#### Invoke-GraphOpenInboxFinder
This module attempts to locate mailboxes in a tenant that have allowed other users to read them. By providing a userlist the module will attempt to access the inbox of each user and display if it was successful. The access token needs to be scoped to Mail.Read.Shared or Mail.ReadWrite.Shared for this to work. 
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
Userlist       - A list of usernames one per line
```
```PowerShell
Invoke-GraphOpenInboxFinder -Tokens $tokens -Userlist users.txt
```

![Untitled](https://www.blackhillsinfosec.com/wp-content/uploads/2023/10/Untitled-19.png)


#### Get-TenantID
This module attempts to gather a tenant ID associated with a domain.
```
--OPTIONS--
Domain   - Pass the $tokens global variable after authenticating to this parameter
```
```PowerShell
Get-TenantID -Domain 
```
