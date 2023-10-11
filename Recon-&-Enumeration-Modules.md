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

![Untitled](https://github.com/dafthack/GraphRunner/assets/2296229/0c61d8ee-0790-49b9-a560-d8311ffec3d9)

![Untitled](https://github.com/dafthack/GraphRunner/assets/2296229/f39271fc-89d2-498a-9670-1ebe8e76ac62)

![Untitled](https://github.com/dafthack/GraphRunner/assets/2296229/af58ee4f-d39b-4b27-91f4-fb09f693d098)

![Untitled](https://github.com/dafthack/GraphRunner/assets/2296229/7a020462-980f-4a97-bc0e-7157126fcadd)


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

![Untitled](https://github.com/dafthack/GraphRunner/assets/2296229/cf4a5728-7508-4d0f-8231-76967a0d06ef)


#### Invoke-DumpApps
This module helps identify malicious app registrations. It will dump a list of Azure app registrations from the tenant including permission scopes and users that have consented to the apps. Additionally, it will list external apps that are not owned by the current tenant or by Microsoft's main app tenant. This is a good way to find third-party external apps that users may have consented to. 
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
```
```PowerShell
Invoke-DumpApps -Tokens $tokens
```

![Untitled](https://github.com/dafthack/GraphRunner/assets/2296229/0757941d-a340-4621-b988-52a0afb1432b)

![Untitled](https://github.com/dafthack/GraphRunner/assets/2296229/05acbc3a-f12e-4590-a438-6ec9d2891826)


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

![Untitled](https://github.com/dafthack/GraphRunner/assets/2296229/e7b937bf-0ce7-4595-83d5-4cd49de2b74b)


#### Get-UpdatableGroups
Gets groups that may be able to be modified by the current user
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
```
```PowerShell
Get-UpdatableGroups -Tokens $tokens
```

![Untitled](https://github.com/dafthack/GraphRunner/assets/2296229/4a2a2291-d0ce-4186-8cbe-e31b37734aa3)


#### Get-DynamicGroups
Finds dynamic groups and displays membership rules
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
```
```PowerShell
Get-DynamicGroups -Tokens $tokens
```

![Untitled](https://github.com/dafthack/GraphRunner/assets/2296229/6d14a1e8-c2e5-4574-91a0-89884f5b4696)


#### Get-SharePointSiteURLs
Gets a list of SharePoint site URLs visible to the current user
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
```
```PowerShell
Get-SharePointSiteURLs -Tokens $tokens
```

![Untitled](https://github.com/dafthack/GraphRunner/assets/2296229/5129a3c6-28c9-4c86-8f8f-af79cda1572b)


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

![Untitled](https://github.com/dafthack/GraphRunner/assets/2296229/e7de07ec-7c09-41ae-ab81-fd3958c1bd40)


#### Get-TenantID
This module attempts to gather a tenant ID associated with a domain.
```
--OPTIONS--
Domain   - Pass the $tokens global variable after authenticating to this parameter
```
```PowerShell
Get-TenantID -Domain 
```
