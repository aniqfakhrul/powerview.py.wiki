### `Available Modules`

```cs
PV > 
Add-ADComputer                 ConvertFrom-SID                Get-DomainDNSZone              Get-GPOLocalGroup              Get-ObjectAcl                  Set-DomainCATemplate 
Add-ADUser                     Find-ForeignGroup              Get-DomainForeignGroupMember   Get-NamedPipes                 Get-ObjectOwner                Set-DomainComputerPassword 
Add-CATemplate                 Find-ForeignUser               Get-DomainForeignUser          Get-NetComputer                Invoke-Kerberoast              Set-DomainDNSRecord 
Add-CATemplateAcl              Find-LocalAdminAccess          Get-DomainGPO                  Get-NetDomain                  Remove-ADComputer              Set-DomainObject 
Add-DomainCATemplate           Get-ADObject                   Get-DomainGPOLocalGroup        Get-NetDomainController        Remove-ADUser                  Set-DomainObjectOwner 
Add-DomainCATemplateAcl        Get-CA                         Get-DomainGroup                Get-NetGPO                     Remove-DomainComputer          Set-DomainUserPassword 
Add-DomainComputer             Get-CATemplate                 Get-DomainGroupMember          Get-NetGroup                   Remove-DomainDNSRecord         Set-Object 
Add-DomainDNSRecord            Get-Domain                     Get-DomainOU                   Get-NetGroupmember             Remove-DomainGroupMember       Set-ObjectOwner 
Add-DomainGroupMember          Get-DomainCA                   Get-DomainObject               Get-NetOU                      Remove-DomainObjectAcl         clear 
Add-DomainObjectAcl            Get-DomainCATemplate           Get-DomainObjectAcl            Get-NetSession                 Remove-DomainUser              exit 
Add-DomainUser                 Get-DomainComputer             Get-DomainObjectOwner          Get-NetShare                   Remove-GroupMember             
Add-GroupMember                Get-DomainController           Get-DomainTrust                Get-NetTrust                   Remove-ObjectAcl               
Add-ObjectAcl                  Get-DomainDNSRecord            Get-DomainUser                 Get-NetUser                    Set-CATemplate                 
```

### `Get-DomainObject` @ `Get-ADObject` 

```cs
# Options
-Count        -Domain       -Identity     -LDAPFilter   -NoWrap       -Properties   -Select       -Where

# Examples
PV > Get-DomainObject
PV > Get-DomainObject -Domain domain.local
PV > Get-DomainObject -Identity user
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

### `Get-DomainGPOLocalGroup` @ `Get-GPOLocalGroup` 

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
PV > Get-DomainGroup
PV > Get-DomainGroup -Identity "Domain Admins"
PV > Get-DomainGroup -MemberIdentity "user"
PV > Get-DomainGroup -Domain domain.local
PV > Get-DomainGroup -AdminCount
```

### `Get-DomainGroupMember` @ `Get-NetGroupmember`

```cs
# Options
-Count        -Domain       -Identity     -LDAPFilter   -NoWrap       -Select       -Where

# Examples
PV > Get-DomainGroupMember -Identity "Domain Admins"
PV > Get-DomainGroupMember -Identity "Domain Admins" -Domain domain.local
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

### `Get-NamedPipes` 

```cs
# Options
-Computer       -ComputerName   -Count          -Domain         -Name           -NoWrap

# Examples
PV > Get-NamedPipes -ComputerName DC01
PV > Get-NamedPipes -Computer DC01
PV > Get-NamedPipes -Domain domain.local -Computer DC01
PV > Get-NamedPipes -Computer DC01 -Name lsarpc
```

### `Get-Shares` @ `Get-NetShares`

```cs
# Options
-Computer       -ComputerName   -Count          -Domain         -NoWrap

# Examples
PV > Get-Shares -Computer DC01
PV > Get-Shares -ComputerName DC01
PV > Get-Shares -ComputerName DC01 -Domain domain.local
```

### `Get-NetSession` 

```cs
# Options
-Computer       -ComputerName   -Count          -Domain 

# Examples
PV > Get-NetSession -Computer DC01
PV > Get-NetSession -ComputerName DC01
PV > Get-NetSession -ComputerName DC01 -Domain domain.local
```

### `Add-DomainComputer` @ `Add-ADComputer` 

```cs
# Options
-ComputerName   -ComputerPass   -Domain

# Examples
PV > Add-DomainComputer -ComputerName NewComputer -ComputerPass Password123! -Domain domain.local
```

### `Add-DomainUser` @ `Add-ADUser` 

```cs
# Options
-BaseDN     -Domain     -UserName   -UserPass

# Examples
PV > Add-DomainUser -UserName NewUser -UserPass Password123! -Domain domain.local
PV > Add-DomainUser -UserName NewUser2 -UserPass Password123! -BaseDN 'CN=Computers,DC=DOMAIN,DC=local'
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
PV > Add-DomainGroupMember -Identity "Domain Admins" -Members NewUser -Domain domain.local
```

### `Add-DomainObjectAcl` @ `Add-ObjectAcl`

```cs
# Options
-Domain              -PrincipalIdentity   -Rights              -TargetIdentity

# Examples
PV > Add-DomainObjectAcl -TargetIdentity "DC=RANGE,DC=local" -PrincipalIdentity NewUser -Rights DCSync
PV > Add-DomainObjectAcl -TargetIdentity "DC=RANGE,DC=local" -PrincipalIdentity NewUser -Rights All
PV > Add-DomainObjectAcl -TargetIdentity "DC=RANGE,DC=local" -PrincipalIdentity NewUser -Rights ResetPassword
PV > Add-DomainObjectAcl -TargetIdentity "DC=RANGE,DC=local" -PrincipalIdentity NewUser -Rights WriteMembers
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
PV > Set-DomainComputerPassword -Identity NewComputer -OldPassword Password123! -AccountPassword Password1234! -Domain range.local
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

