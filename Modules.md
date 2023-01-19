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

```cs
# Options
-Count         -Domain        -Identity      -NoWrap        -Properties    -ResolveSIDs   -Select        -Where

# Examples
```

### `Get-DomainDNSRecord` 

```cs
# Options


# Examples

```

### `Get-DomainDNSZone` 

```cs
# Options


# Examples

```

### `Get-DomainGPO` @ `Get-NetGPO`

```cs
# Options


# Examples

```

### `Get-DomainGPOLocalGroup` 

```cs
# Options


# Examples

```

### `Get-DomainGroup` @ `Get-NetGroup`

```cs
# Options


# Examples

```

### `Get-DomainGroupMember` @ `Get-NetGroupmember`

```cs
# Options


# Examples

```

### `Get-DomainOU` @ `Get-NetOU`

```cs
# Options


# Examples

```

### `Get-DomainObject` 

```cs
# Options


# Examples

```

### `Get-DomainObjectAcl` @ `Get-ObjectAcl`

```cs
# Options


# Examples

```

### `Get-DomainObjectOwner` @ `Get-ObjectOwner`

```cs
# Options


# Examples

```

### `Get-DomainTrust` @ `Get-NetTrust`

```cs
# Options


# Examples

```

### `Get-DomainUser` @ `Get-NetUser`

```cs
# Options


# Examples

```

### `Get-GPOLocalGroup` 

```cs
# Options


# Examples

```

### `Get-NamedPipes` 

```cs
# Options


# Examples

```

### `Get-NamedPipes` 

```cs
# Options


# Examples

```

### `Get-Shares` @ `Get-NetShares`

```cs
# Options


# Examples

```

### `Add-ADComputer` 

```cs
# Options


# Examples

```

### `Add-ADUser` 

```cs
# Options


# Examples

```

### `Add-DomainComputer` 

```cs
# Options


# Examples

```

### `Add-DomainDNSRecord` 

```cs
# Options


# Examples

```

### `Add-DomainGroupMember` 

```cs
# Options


# Examples

```

### `Add-DomainObjectAcl` 

```cs
# Options


# Examples

```

### `Add-DomainUser` 

```cs
# Options


# Examples

```

### `Add-GroupMember` 

```cs
# Options


# Examples

```

### `Add-ObjectAcl` 

```cs
# Options


# Examples

```

### `Set-CATemplate` 

```cs
# Options


# Examples

```

### `Set-DomainCATemplate` 

```cs
# Options


# Examples

```

### `Set-DomainComputerPassword` 

```cs
# Options


# Examples

```

### `Set-DomainDNSRecord` 

```cs
# Options


# Examples

```

### `Set-DomainObject` 

```cs
# Options


# Examples

```

### `Set-DomainObjectOwner` 

```cs
# Options


# Examples

```

### `Set-DomainUserPassword` 

```cs
# Options


# Examples

```

### `Set-Object` 

```cs
# Options


# Examples

```

### `Set-ObjectOwner` 

```cs
# Options


# Examples

```

### `Remove-ADComputer` 

```cs
# Options


# Examples

```

### `Remove-ADUser` 

```cs
# Options


# Examples

```

### `Remove-DomainComputer` 

```cs
# Options


# Examples

```

### `Remove-DomainDNSRecord` 

```cs
# Options


# Examples

```

### `Remove-DomainGroupMember` 

```cs
# Options


# Examples

```

### `Remove-DomainObjectAcl` 

```cs
# Options


# Examples

```

### `Remove-DomainUser` 

```cs
# Options


# Examples

```

### `Remove-GroupMember` 

```cs
# Options


# Examples

```

### `Remove-ObjectAcl` 

```cs
# Options


# Examples

```

### `Find-LocalAdminAccess` 

```cs
# Options


# Examples

```

### `ConvertFrom-SID` 

```cs
# Options


# Examples

```

### `Invoke-Kerberoast`

```cs
# Options


# Examples

```

### `clear`

```cs
# Options


# Examples

```

### `exit`

```cs
# Options


# Examples

```

