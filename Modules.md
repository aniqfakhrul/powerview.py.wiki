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
PV > Get-DomainController
PV > Get-DomainController -Domain domain.local 
PV > Get-DomainController -ResolveSIDs
```

### `Get-DomainDNSRecord` 

```cs
# Options
-Count        -Domain       -Identity     -NoWrap       -Properties   -Select       -Where        -ZoneName

# Examples
PV > Get-DomainDNSRecord 
PV > Get-DomainDNSRecord -Domain domain.local
PV > Get-DomainDNSRecord -Identity DC01
PV > Get-DomainDNSRecord -ZoneName domain.local
```

### `Get-DomainDNSZone` 

```cs
# Options
-Count        -Domain       -Identity     -NoWrap       -Properties   -Select       -Where

# Examples
PV > Get-DomainDNSZone
PV > Get-DomainDNSZone -Domain domain.local
PV > Get-DomainDNSZone -Identity domain.local
```

### `Get-DomainGPO` @ `Get-NetGPO`

```cs
# Options
-Count        -Domain       -Identity     -LDAPFilter   -NoWrap       -Properties   -Select       -Where

# Examples
PV > Get-DomainGPO
PV > Get-DomainGPO -Domain domain.local
PV > Get-DomainGPO -Identity "{31B2F340-016D-11D2-945F-00C04FB984F9}"
```

### `Get-DomainGPOLocalGroup` 

```cs
# Options
-Count        -Domain       -Identity     -LDAPFilter   -NoWrap       -Select       -Where

# Examples
PV > Get-DomainGPOLocalGroup
PV > Get-DomainGPOLocalGroup -Domain domain.local
```

### `Get-DomainGroup` @ `Get-NetGroup`

```cs
# Options
-AdminCount       -Domain           -LDAPFilter       -NoWrap           -Select           
-Count            -Identity         -MemberIdentity   -Properties       -Where

# Examples

```

### `Get-DomainGroupMember` @ `Get-NetGroupmember`

```cs
# Options
-Count        -Domain       -Identity     -LDAPFilter   -NoWrap       -Select       -Where

# Examples

```

### `Get-DomainOU` @ `Get-NetOU`

```cs
# Options
-Count        -Domain       -GPLink       -Identity     -LDAPFilter   -NoWrap       -Properties   -Select       -Where

# Examples
PV > Get-DomainOU
PV > Get-DomainOU -Domain domain.local
PV > Get-DomainOU -GPLink "{6AC1786C-016F-11D2-945F-00C04fB984F9}"
```

### `Get-DomainObject` 

```cs
# Options
-Count        -Domain       -Identity     -LDAPFilter   -NoWrap       -Properties   -Select       -Where

# Examples
PV > Get-DomainObject
PV > Get-DomainObject -Domain domain.local
PV > Get-DomainObject -Identity user
```

### `Get-DomainObjectAcl` @ `Get-ObjectAcl`

```cs
# Options
-Count                -Identity             -ResolveGUIDs         -Select               
-Domain               -NoWrap               -SecurityIdentifier   -Where

# Examples
PV > Get-DomainObjectAcl 
PV > Get-DomainObjectAcl -Domain domain.local
PV > Get-DomainObjectAcl -Identity user
PV > Get-DomainObjectAcl -Identity user -ResolveGUIDs
PV > Get-DomainObjectAcl -Identity user -SecurityIdentifier "S-1-5-11"
```

### `Get-DomainObjectOwner` @ `Get-ObjectOwner`

```cs
# Options
-Count        -Domain       -Identity     -NoWrap       -ResolveSID   -Select       -Where

# Examples
PV > Get-DomainObjectOwner 
PV > Get-DomainObjectOwner -Domain domain.local
PV > Get-DomainObjectOwner -Identity user
PV > Get-DomainObjectOwner -Identity user -ResolveSID   
```

### `Get-DomainTrust` @ `Get-NetTrust`

```cs
# Options
-Count        -Domain       -Identity     -NoWrap       -Properties   -Select       -Where

# Examples

```

### `Get-DomainUser` @ `Get-NetUser`

```cs
# Options
-AdminCount           -DisallowDelegation   -LDAPFilter           -PreAuthNotRequired   -SPN                  -Unconstrained 
-AllowDelegation      -Domain               -NoWrap               -Properties           -Select               -Where 
-Count                -Identity             -PassNotRequired      -RBCD                 -TrustedToAuth

# Examples
PV > Get-DomainUser
PV > Get-DomainUser -Identity user
PV > Get-DomainUser -Identity user -Properties *
PV > Get-DomainUser -AdminCount
PV > Get-DomainUser -DisallowDelegation
PV > Get-DomainUser -PreAuthNotRequired
PV > Get-DomainUser -SPN
PV > Get-DomainUser -Unconstrained
PV > Get-DomainUser -PassNotRequired
PV > Get-DomainUser -RBCD
PV > Get-DomainUser -TrustedToAuth
PV > Get-DomainUser -AllowDelegation
```

### `Get-GPOLocalGroup` 

```cs
# Options
-Count        -Domain       -Identity     -LDAPFilter   -NoWrap       -Select       -Where

# Examples
PV > Get-GPOLocalGroup 
PV > Get-GPOLocalGroup -Domain domain.local
```

### `Get-NamedPipes` 

```cs
# Options
-Computer       -ComputerName   -Count          -Domain         -Name           -NoWrap

# Examples

```

### `Get-Shares` @ `Get-NetShares`

```cs
# Options
-Computer       -ComputerName   -Count          -Domain         -NoWrap

# Examples

```

### `Add-DomainComputer` @ `Add-ADComputer` 

```cs
# Options
-ComputerName   -ComputerPass   -Domain

# Examples

```

### `Add-DomainUser` @ `Add-ADUser` 

```cs
# Options
-BaseDN     -Domain     -UserName   -UserPass

# Examples

```

### `Add-DomainDNSRecord` 

```cs
# Options
-Domain          -RecordAddress   -RecordName      -ZoneName

# Examples

```

### `Add-DomainGroupMember` @ `Add-GroupMember`

```cs
# Options
-Domain     -Identity   -Members

# Examples

```

### `Add-DomainObjectAcl` @ `Add-ObjectAcl`

```cs
# Options
-Domain              -PrincipalIdentity   -Rights              -TargetIdentity

# Examples

```

### `Set-DomainCATemplate` @ `Set-CATemplate` 

```cs
# Options
-Append     -Clear      -Domain     -Identity   -Set

# Examples

```

### `Set-DomainComputerPassword` 

```cs
# Options
-AccountPassword   -Domain            -Identity          -OldPassword

# Examples

```

### `Set-DomainDNSRecord` 

```cs
# Options
-Domain          -RecordAddress   -RecordName      -ZoneName

# Examples

```

### `Set-DomainObject` @ `Set-Object`

```cs
# Options
-Append     -Clear      -Domain     -Identity   -Set

# Examples

```

### `Set-DomainObjectOwner` @ `Set-ObjectOwner`

```cs
# Options
-Domain              -PrincipalIdentity   -TargetIdentity

# Examples

```

### `Set-DomainUserPassword` 

```cs
# Options
-AccountPassword   -Domain            -Identity          -OldPassword

# Examples

```

### `Remove-DomainComputer` @ `Remove-ADComputer` 

```cs
# Options
-ComputerName   -Domain

# Examples

```

### `Remove-DomainUser` @ `Remove-ADUser` 

```cs
# Options
-Domain     -Identity

# Examples

```

### `Remove-DomainDNSRecord` 

```cs
# Options
-Domain     -Identity   -ZoneName

# Examples

```

### `Remove-DomainGroupMember` 

```cs
# Options
-Domain     -Identity   -Members

# Examples

```

### `Remove-DomainObjectAcl` @ `Remove-ObjectAcl`

```cs
# Options
-Domain              -PrincipalIdentity   -Rights              -TargetIdentity

# Examples

```

### `Remove-GroupMember` 

```cs
# Options
-Domain     -Identity   -Members

# Examples

```

### `Find-LocalAdminAccess` 

```cs
# Options
-Computer       -ComputerName   -Count          -Domain

# Examples

```

### `ConvertFrom-SID` 

```cs
# Options
-Domain      -ObjectSID

# Examples

```

### `Invoke-Kerberoast`

```cs
# Options
-Domain       -Identity     -LDAPFilter   -NoWrap       -Opsec        -Properties

# Examples

```

### `clear`

```cs
-> 
```

### `exit`

```cs
-> 
```

