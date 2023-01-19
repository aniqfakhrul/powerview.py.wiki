### `Available Modules`

```cs
PV > 
Add-ADComputer               Find-LocalAdminAccess        Get-DomainDNSZone            Get-DomainUser               Get-NetShares                Remove-DomainDNSRecord       Set-DomainObject 
Add-ADUser                   Get-ADObject                 Get-DomainGPO                Get-GPOLocalGroup            Get-NetTrust                 Remove-DomainGroupMember     Set-DomainObjectOwner 
Add-DomainComputer           Get-CA                       Get-DomainGPOLocalGroup      Get-NamedPipes               Get-NetUser                  Remove-DomainObjectAcl       Set-DomainUserPassword 
Add-DomainDNSRecord          Get-CATemplate               Get-DomainGroup              Get-NetComputer              Get-ObjectAcl                Remove-DomainUser            Set-Object 
Add-DomainGroupMember        Get-Domain                   Get-DomainGroupMember        Get-NetDomain                Get-ObjectOwner              Remove-GroupMember           Set-ObjectOwner 
Add-DomainObjectAcl          Get-DomainCA                 Get-DomainOU                 Get-NetDomainController      Get-Shares                   Remove-ObjectAcl             clear 
Add-DomainUser               Get-DomainCATemplate         Get-DomainObject             Get-NetGPO                   Invoke-Kerberoast            Set-CATemplate               exit 
Add-GroupMember              Get-DomainComputer           Get-DomainObjectAcl          Get-NetGroup                 Remove-ADComputer            Set-DomainCATemplate         
Add-ObjectAcl                Get-DomainController         Get-DomainObjectOwner        Get-NetGroupmember           Remove-ADUser                Set-DomainComputerPassword   
ConvertFrom-SID              Get-DomainDNSRecord          Get-DomainTrust              Get-NetOU                    Remove-DomainComputer        Set-DomainDNSRecord 
```

### `Get-ADObject` 

```cs
# Options
-Count        -Domain       -Identity     -LDAPFilter   -NoWrap       -Properties   -Select       -Where

# Examples
PV > Get-ADObject
PV > Get-ADObject -Domain domain.local
PV > Get-ADObject -Identity user
```

### `Get-DomainCA` @ `Get-CA` 

```cs
# Options
-Count        -Domain       -NoWrap       -Properties   -Select       -Where

# Examples
PV > Get-DomainCA
PV > Get-DomainCA -Domain domain.local 
```

### `Get-DomainCATemplate` @ `Get-CATemplate` 

```cs
# Options
-Count         -Enabled       -NoWrap        -ResolveSIDs   -Vulnerable    
-Domain        -Identity      -Properties    -Select        -Where

# Examples
PV > Get-DomainCATemplate 
PV > Get-DomainCATemplate -Domain domain.local 
PV > Get-DomainCATemplate -Enabled -ResolveSIDs -Vulnerable
```

### `Get-Domain` @ `Get-NetDomain`

```cs
# Options
-Count        -Domain       -Identity     -NoWrap       -Properties   -Select       -Where

# Examples
PV > Get-Domain
PV > Get-Domain -Domain domain.local
```

### `Get-DomainComputer` @ `Get-NetComputer`

```cs
# Options
-Count           -Identity        -NoWrap          -RBCD            -SPN             -Unconstrained   
-Domain          -LAPS            -Printers        -ResolveIP       -Select          -Where           
-ExcludeDCs      -LDAPFilter      -Properties      -ResolveSIDs     -TrustedToAuth

# Examples
PV > Get-DomainComputer
PV > Get-DomainComputer -Domain domain.local
PV > Get-DomainComputer -Identity DC01
PV > Get-DomainComputer -Identity DC01 -ResolveIP
PV > Get-DomainComputer -RBCD
PV > Get-DomainComputer -Printers
PV > Get-DomainComputer -ResolveSIDs
PV > Get-DomainComputer -ExcludeDCs
PV > Get-DomainComputer -Unconstrained   
```

### `Get-DomainController` @ `Get-NetDomainController`

```
```

### `Get-DomainDNSRecord` 

```
```

### `Get-DomainDNSZone` 

```
```

### `Get-DomainGPO` @ `Get-NetGPO`

```
```

### `Get-DomainGPOLocalGroup` 

```
```

### `Get-DomainGroup` @ `Get-NetGroup`

```
```

### `Get-DomainGroupMember` @ `Get-NetGroupmember`

```
```

### `Get-DomainOU` @ `Get-NetOU`

```
```

### `Get-DomainObject` 

```
```

### `Get-DomainObjectAcl` @ `Get-ObjectAcl`

```
```

### `Get-DomainObjectOwner` @ `Get-ObjectOwner`

```
```

### `Get-DomainTrust` @ `Get-NetTrust`

```
```

### `Get-DomainUser` @ `Get-NetUser`

```
```

### `Get-GPOLocalGroup` 

```
```

### `Get-NamedPipes` 

```
```

### `Get-NamedPipes` 

```
```

### `Get-Shares` @ `Get-NetShares`

```
```

### `Add-ADComputer` 

```
```

### `Add-ADUser` 

```
```

### `Add-DomainComputer` 

```
```

### `Add-DomainDNSRecord` 

```
```

### `Add-DomainGroupMember` 

```
```

### `Add-DomainObjectAcl` 

```
```

### `Add-DomainUser` 

```
```

### `Add-GroupMember` 

```
```

### `Add-ObjectAcl` 

```
```

### `Set-CATemplate` 

```
```

### `Set-DomainCATemplate` 

```
```

### `Set-DomainComputerPassword` 

```
```

### `Set-DomainDNSRecord` 

```
```

### `Set-DomainObject` 

```
```

### `Set-DomainObjectOwner` 

```
```

### `Set-DomainUserPassword` 

```
```

### `Set-Object` 

```
```

### `Set-ObjectOwner` 

```
```

### `Remove-ADComputer` 

```
```

### `Remove-ADUser` 

```
```

### `Remove-DomainComputer` 

```
```

### `Remove-DomainDNSRecord` 

```
```

### `Remove-DomainGroupMember` 

```
```

### `Remove-DomainObjectAcl` 

```
```

### `Remove-DomainUser` 

```
```

### `Remove-GroupMember` 

```
```

### `Remove-ObjectAcl` 

```
```

### `Find-LocalAdminAccess` 

```
```

### `ConvertFrom-SID` 

```
```

### `Invoke-Kerberoast`

```
```

### `clear`

```
```

### `exit`

```
```

