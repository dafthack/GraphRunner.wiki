# Invoke-GraphRunner

Runs Invoke-GraphRecon, Get-AzureADUsers, Get-SecurityGroups, Invoke-DumpCAPS, Invoke-DumpApps, and then uses the default_detectors.json file to search with Invoke-SearchMailbox, Invoke-SearchSharePointAndOneDrive, and Invoke-SearchTeams.

```PowerShell
Invoke-GraphRunner -Tokens $tokens
```

![image](https://github.com/dafthack/GraphRunner/assets/2296229/fde4e021-1907-445a-8bb9-9816f042c070)
