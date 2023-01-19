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

### `Get-CA` @ `Get-DomainCA` 

```cs
PV > Get-DomainCA
PV > Get-DomainCA -Domain domain.local -NoWrap
PV > Get-DomainCA -Domain domain.local -Count
```

### `Get-CATemplate` 

```
PV > Get-CATemplate
PV > Get-CATemplate -Domain domain.local -NoWrap
PV > Get-CATemplate -Domain domain.local -Count
PV > Get-CATemplate -Select 1
PV > Get-CATemplate -Select cn,name
PV > Get-CATemplate -Properties cn
PV > Get-CATemplate -Where 'cn contains CA'
```

### `Get-Domain` @ `Get-NetDomain`

```
PV > Get-Domain
PV > Get-Domain -Domain domain.local
PV > Get-Domain -Domain domain.local -Count
PV > Get-Domain -Properties dc,name
PV > Get-Domain -Select wellKnownObjects
PV > Get-Domain -Select 1
PV > Get-Domain -Select dc -Where 'dc contains local'
PV > Get-Domain -Select dc -Where 'dc not local'
```

### `Get-DomainComputer` @ `Get-NetComputer`

```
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

