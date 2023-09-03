# Pillage

#### Invoke-SearchMailbox
This module uses the Graph search API to search for specific terms in emails and allows the user to download them including attachments.
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
SearchTerm     - The term you want to search for in the mailbox
MessageCount   - The amount of messages returned in the search results (default = 25)
```
```PowerShell
Invoke-SearchMailbox -Tokens $tokens -SearchTerm "password" -MessageCount 40
```

#### Invoke-SearchSharePointAndOneDrive
This module uses the Graph search API to search for specific terms in all SharePoint and OneDrive drives available to the logged in user. It prompts the user which files they want to download.
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
SearchTerm     - The term you want to search for. This accepts KQL queries so you can use terms like "filetype", "content", and more.
MessageCount   - The amount of files returned in the search results (default = 25)
```
```PowerShell
Invoke-SearchSharePointAndOneDrive -Tokens $tokens -SearchTerm 'password filetype:xlsx'
```

#### Invoke-SearchTeams
This module uses the Substrate search API to search for specific terms in Teams channels visible to the logged in user.
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
SearchTerm     - The term you want to search for in Teams messages
ResultSize     - The amount of messages returned in the search results (default = 50)
```
```PowerShell
Invoke-SearchTeams -Tokens $tokens -SearchTerm "password" -ResultSize 100
```

#### Invoke-SearchUserAttributes
This module will query user attributes from the directory and search through them for a specific term.
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
SearchTerm     - The term you want to search across user attributes
```
```PowerShell
Invoke-SearchUserAttributes -Tokens $tokens -SearchTerm "password"
```

#### Get-Inbox
This module will pull the latest emails from the inbox of a particular user.
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
userid         - Email address of the mailbox you want to read
```
```PowerShell
Get-Inbox -Tokens $tokens -userid
```