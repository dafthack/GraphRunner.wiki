# Pillage

#### Get-Inbox
This module will pull the latest emails from the inbox of a particular user.
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
userid         - Email address of the mailbox you want to read
```
```PowerShell
Get-Inbox -Tokens $tokens -useerid
```


#### Invoke-UserAttributeSearch
This module will query user attributes from the directory and search through them for a specific term.
```
--OPTIONS--
Tokens         - Pass the $tokens global variable after authenticating to this parameter
SearchTerm     - The term you want to search across user attributes
```
```PowerShell
Invoke-UserAttributeSearch -Tokens $tokens -SearchTerm "password"
```