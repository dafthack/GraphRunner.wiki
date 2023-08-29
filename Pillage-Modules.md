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