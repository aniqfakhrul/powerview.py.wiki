### `Get-DomainUser`

**Description**

Query for all users or specific user objects in AD.

**Aliases**

None

**Syntax**

```bash
PV > Get-DomainUser
-AdminCount         -DisallowDelegation  -LDAPFilter          -NoWrap              -PreAuthNotRequired  -ShadowCred          -TableView
-AllowDelegation    -Enabled             -LockedOut            -OutFile             -Properties          -SortBy              -TrustedToAuth
-Count              -Disabled            -MemberOf            -PassExpired          -Raw                 -SPN                 -Unconstrained
-Department         -Identity            -NoCache             -PassNotRequired      -RBCD                -SearchBase          -Where
-Select             -NoVulnCheck         -Server
```

**Examples**

```bash
PV > Get-DomainUser Administrator
PV > Get-DomainUser -SPN
PV > Get-DomainUser -PreAuthNotRequired
PV > Get-DomainUser -Properties samaccountname,description
PV > Get-DomainUser -Where 'samaccountname contains admin'
PV > Get-DomainUser -AdminCount
PV > Get-DomainUser -Unconstrained
PV > Get-DomainUser -TrustedToAuth
PV > Get-DomainUser -RBCD
PV > Get-DomainUser -ShadowCred
PV > Get-DomainUser -Enabled
PV > Get-DomainUser -Count
```

**Parameters**

```bash
# With Argument
-Identity =
-Properties =
-LDAPFilter =
-SearchBase =
-Server =
-Select =
-Where =
-SortBy =
-OutFile =
-MemberOf =
-Department =

# No Argument
-TableView
-Count
-SPN
-AdminCount
-LockedOut
-PassExpired
-PassNotRequired
-RBCD
-ShadowCred
-PreAuthNotRequired
-TrustedToAuth
-AllowDelegation
-DisallowDelegation
-Unconstrained
-Enabled
-Disabled
-NoWrap
-NoCache
-NoVulnCheck
-Raw
```

### `Get-DomainComputer`

**Description**

Query for all computers or specific computer objects in AD.

**Aliases**

None

**Syntax**

```bash
PV > Get-DomainComputer
-BitLocker       -ExcludeDCs      -IncludeIP       -NoCache         -Obsolete        -Printers        -ResolveSIDs     -ShadowCred      -TrustedToAuth
-Count           -Enabled         -Identity        -NoVulnCheck     -OutFile         -Properties      -RBCD            -SortBy          -Unconstrained
-Disabled        -GMSAPassword    -LAPS            -NoWrap          -Pre2K           -Raw             -SearchBase      -SPN             -WDS
-Select          -Server          -TableView       -Where           -LDAPFilter      -NotWorkstation  -Workstation
```

**Examples**

```bash
PV > Get-DomainComputer DC01
PV > Get-DomainComputer -Unconstrained
PV > Get-DomainComputer -LAPS
PV > Get-DomainComputer -Properties dnshostname,operatingsystem -TableView
PV > Get-DomainComputer -GMSAPassword
PV > Get-DomainComputer -Printers
PV > Get-DomainComputer -IncludeIP
PV > Get-DomainComputer -ExcludeDCs
```

**Parameters**

```bash
# With Argument
-Identity =
-Properties =
-LDAPFilter =
-SearchBase =
-Server =
-Select =
-Where =
-SortBy =
-OutFile =

# No Argument
-ResolveSIDs
-TableView
-Count
-Unconstrained
-Enabled
-Disabled
-Workstation
-NotWorkstation
-Obsolete
-TrustedToAuth
-WDS
-LAPS
-BitLocker
-GMSAPassword
-Pre2K
-RBCD
-ShadowCred
-SPN
-Printers
-ExcludeDCs
-IncludeIP
-NoWrap
-NoCache
-NoVulnCheck
-Raw
```

### `Get-DomainGroup`

**Description**

Query for all groups or specific group objects in AD.

**Aliases**

None

**Syntax**

```bash
PV > Get-DomainGroup
-AdminCount      -Identity        -MemberIdentity  -NoWrap          -Properties      -Select          -SortBy          -Where
-Count           -LDAPFilter      -NoCache         -OutFile         -Raw             -SearchBase      -TableView
-NoVulnCheck     -Server
```

**Examples**

```bash
PV > Get-DomainGroup "Domain Admins"
PV > Get-DomainGroup -AdminCount
PV > Get-DomainGroup -MemberIdentity administrator
```

**Parameters**

```bash
# With Argument
-Identity =
-Properties =
-LDAPFilter =
-SearchBase =
-MemberIdentity =
-Server =
-Select =
-Where =
-SortBy =
-OutFile =

# No Argument
-AdminCount
-TableView
-Count
-NoWrap
-NoCache
-NoVulnCheck
-Raw
```

### `Get-DomainGroupMember`

**Description**

Query the members for a specific domain group.

**Aliases**

None

**Syntax**

```bash
PV > Get-DomainGroupMember
-Count       -Identity    -NoCache     -NoWrap      -OutFile     -Raw         -Select      -Server      -SortBy      -TableView   -Where
-LDAPFilter  -NoVulnCheck
```

**Examples**

```bash
PV > Get-DomainGroupMember -Identity "Domain Admins"
PV > Get-DomainGroupMember "Domain Admins" -Count
```

**Parameters**

```bash
# With Argument
-Identity =          # (required)
-LDAPFilter =
-Server =
-Select =
-Where =
-SortBy =
-OutFile =

# No Argument
-TableView
-Count
-NoWrap
-NoCache
-NoVulnCheck
-Raw
```

### `Get-DomainOU`

**Description**

Query for all OUs or specific OU objects in AD.

**Aliases**

None

**Syntax**

```bash
PV > Get-DomainOU
-Count           -Identity        -NoCache         -OutFile         -Raw             -SearchBase      -SortBy          -Where
-GPLink          -LDAPFilter      -NoVulnCheck     -Properties      -ResolveGPLink   -Select          -TableView       -Writable
-NoWrap          -Server
```

**Examples**

```bash
PV > Get-DomainOU
PV > Get-DomainOU -Identity "IT Department"
PV > Get-DomainOU -ResolveGPLink
PV > Get-DomainOU -Writable
```

**Parameters**

```bash
# With Argument
-Identity =
-Properties =
-GPLink =
-SearchBase =
-LDAPFilter =
-Server =
-Select =
-Where =
-SortBy =
-OutFile =

# No Argument
-Writable
-ResolveGPLink
-TableView
-Count
-NoWrap
-NoCache
-NoVulnCheck
-Raw
```

### `Get-Domain`

**Description**

Query for domain information.

**Aliases**

None

**Syntax**

```bash
PV > Get-Domain
-Count       -Identity    -NoCache     -NoWrap      -OutFile     -Raw         -SearchBase  -Select      -SortBy      -Where
-LDAPFilter  -NoVulnCheck -Properties  -Server      -TableView
```

**Examples**

```bash
PV > Get-Domain
PV > Get-Domain -Properties ms-DS-MachineAccountQuota
```

**Parameters**

```bash
# With Argument
-Identity =
-Properties =
-LDAPFilter =
-SearchBase =
-Server =
-Select =
-Where =
-SortBy =
-OutFile =

# No Argument
-TableView
-Count
-NoWrap
-NoCache
-NoVulnCheck
-Raw
```

### `Get-DomainController`

**Description**

Query for available domain controllers.

**Aliases**

None

**Syntax**

```bash
PV > Get-DomainController
-Count       -Identity    -NoCache     -NoWrap      -OutFile     -Raw         -SearchBase  -Select      -SortBy      -Where
-LDAPFilter  -NoVulnCheck -Properties  -ResolveSIDs -Server      -TableView
```

**Examples**

```bash
PV > Get-DomainController
PV > Get-DomainController -Properties dnshostname,operatingsystem
```

**Parameters**

```bash
# With Argument
-Identity =
-Properties =
-LDAPFilter =
-SearchBase =
-Server =
-Select =
-Where =
-SortBy =
-OutFile =

# No Argument
-ResolveSIDs
-TableView
-Count
-NoWrap
-NoCache
-NoVulnCheck
-Raw
```

### `Get-DomainDNSRecord`

**Description**

Query for available DNS records. It will recurse all DNS zones if -ZoneName is not specified.

**Aliases**

None

**Syntax**

```bash
PV > Get-DomainDNSRecord
-Count       -Identity    -Legacy      -NoCache     -OutFile     -Raw         -SearchBase  -Server      -TableView   -ZoneName
-Forest      -LDAPFilter  -NoVulnCheck -NoWrap      -Properties  -RecordType  -Select      -SortBy      -Where
```

**Examples**

```bash
PV > Get-DomainDNSRecord
PV > Get-DomainDNSRecord -ZoneName domain.local
PV > Get-DomainDNSRecord -RecordType A
```

**Parameters**

```bash
# With Argument
-ZoneName =
-Identity =
-RecordType =
-Properties =
-Server =
-Select =
-Where =
-SortBy =
-OutFile =

# No Argument
-SearchBase
-Legacy
-Forest
-TableView
-Count
-NoWrap
-NoCache
-NoVulnCheck
-Raw
```

### `Get-DomainDNSZone`

**Description**

Query for available DNS zones in the domain.

**Aliases**

None

**Syntax**

```bash
PV > Get-DomainDNSZone
-Count       -Identity    -Legacy      -NoCache     -OutFile     -Raw         -SearchBase  -Server      -TableView
-Forest      -LDAPFilter  -NoVulnCheck -NoWrap      -Properties  -Select      -SortBy      -Where
```

**Examples**

```bash
PV > Get-DomainDNSZone
PV > Get-DomainDNSZone -Forest
PV > Get-DomainDNSZone -Legacy
```

**Parameters**

```bash
# With Argument
-Identity =
-Properties =
-Server =
-Select =
-Where =
-SortBy =
-OutFile =

# No Argument
-SearchBase
-Legacy
-Forest
-TableView
-Count
-NoWrap
-NoCache
-NoVulnCheck
-Raw
```

### `Get-DomainObject`

**Description**

Query for all or specified domain objects in AD.

**Aliases**

```bash
PV > Get-ADObject
```

**Syntax**

```bash
PV > Get-DomainObject
-Count       -Deleted     -Identity    -LDAPFilter  -NoCache     -NoWrap      -OutFile     -Raw         -SearchBase  -Server
-IncludeDeleted           -NoVulnCheck -Properties  -Select      -SortBy      -TableView   -Where
```

**Examples**

```bash
PV > Get-DomainObject -Identity "DC01$"
PV > Get-DomainObject -LDAPFilter "(objectClass=container)"
PV > Get-DomainObject -Deleted
```

**Parameters**

```bash
# With Argument
-Identity =
-Properties =
-LDAPFilter =
-SearchBase =
-Server =
-Select =
-Where =
-SortBy =
-OutFile =

# No Argument
-IncludeDeleted
-Deleted
-TableView
-Count
-NoWrap
-NoCache
-NoVulnCheck
-Raw
```

### `Get-DomainObjectAcl`

**Description**

Query ACLs for a specified AD object.

**Aliases**

```bash
PV > Get-ObjectAcl
```

**Syntax**

```bash
PV > Get-DomainObjectAcl
-Count       -Depth       -Identity    -NoCache     -NoWrap      -Raw         -ResolveGUIDs     -Select      -Server      -Where
-LDAPFilter  -NoVulnCheck -OutFile     -SearchBase  -SecurityIdentifier       -TableView
```

**Examples**

```bash
PV > Get-DomainObjectAcl -Identity Administrator
PV > Get-DomainObjectAcl -Identity "Domain Admins" -ResolveGUIDs
PV > Get-DomainObjectAcl -Identity Administrator -SecurityIdentifier S-1-5-21-xxx-1234
```

**Parameters**

```bash
# With Argument
-Identity =
-LDAPFilter =
-SearchBase =
-Server =
-SecurityIdentifier =
-Depth =                 # (default: 2)
-Select =
-Where =
-OutFile =

# No Argument
-ResolveGUIDs
-TableView
-Count
-NoWrap
-NoCache
-NoVulnCheck
-Raw
```

### `Get-DomainObjectOwner`

**Description**

Query owner of the AD object.

**Aliases**

```bash
PV > Get-ObjectOwner
```

**Syntax**

```bash
PV > Get-DomainObjectOwner
-Count       -Identity    -NoCache     -NoWrap      -OutFile     -Raw         -SearchBase  -Select      -SortBy      -Where
-LDAPFilter  -NoVulnCheck -Server      -TableView
```

**Examples**

```bash
PV > Get-DomainObjectOwner -Identity Administrator
PV > Get-DomainObjectOwner -Identity "Domain Admins"
```

**Parameters**

```bash
# With Argument
-Identity =
-LDAPFilter =
-SearchBase =
-Server =
-Select =
-Where =
-SortBy =
-OutFile =

# No Argument
-TableView
-Count
-NoWrap
-NoCache
-NoVulnCheck
-Raw
```

### `Get-DomainSCCM`

**Description**

Query for SCCM management points.

**Aliases**

```bash
PV > Get-SCCM
```

**Syntax**

```bash
PV > Get-DomainSCCM
-CheckDatalib    -Count           -Identity        -NoCache         -NoWrap          -OutFile         -Raw             -Select          -SortBy
-LDAPFilter      -NoVulnCheck     -Properties      -SearchBase      -Server          -TableView       -Where
```

**Examples**

```bash
PV > Get-DomainSCCM
PV > Get-DomainSCCM -CheckDatalib
```

**Parameters**

```bash
# With Argument
-Identity =
-Properties =
-LDAPFilter =
-SearchBase =
-Server =
-Select =
-Where =
-SortBy =
-OutFile =

# No Argument
-CheckDatalib
-TableView
-Count
-NoWrap
-NoCache
-NoVulnCheck
-Raw
```

### `Get-DomainRBCD`

**Description**

Finds accounts configured for resource-based constrained delegation.

**Aliases**

```bash
PV > Get-RBCD
```

**Syntax**

```bash
PV > Get-DomainRBCD
-Count       -Identity    -NoCache     -NoWrap      -OutFile     -Raw         -SearchBase  -Select      -SortBy      -Where
-LDAPFilter  -NoVulnCheck -Server      -TableView
```

**Examples**

```bash
PV > Get-DomainRBCD
PV > Get-DomainRBCD -Identity DC01$
```

**Parameters**

```bash
# With Argument
-Identity =
-LDAPFilter =
-SearchBase =
-Server =
-Select =
-Where =
-SortBy =
-OutFile =

# No Argument
-TableView
-Count
-NoWrap
-NoCache
-NoVulnCheck
-Raw
```

### `Get-DomainWDS`

**Description**

Query for Windows Deployment Services objects.

**Aliases**

```bash
PV > Get-WDS
```

**Syntax**

```bash
PV > Get-DomainWDS
-Count       -Identity    -NoCache     -NoWrap      -OutFile     -Raw         -SearchBase  -Select      -SortBy      -Where
-LDAPFilter  -NoVulnCheck -Properties  -Server      -TableView
```

**Examples**

```bash
PV > Get-DomainWDS
```

**Parameters**

```bash
# With Argument
-Identity =
-Properties =
-LDAPFilter =
-SearchBase =
-Server =
-Select =
-Where =
-SortBy =
-OutFile =

# No Argument
-TableView
-Count
-NoWrap
-NoCache
-NoVulnCheck
-Raw
```

### `Get-LocalUser`

**Description**

Query local user accounts on a target computer via SAMR.

**Aliases**

None

**Syntax**

```bash
PV > Get-LocalUser
-Computer    -ComputerName -Count       -Identity    -OutFile     -Properties  -Select      -Server      -SortBy      -TableView
```

**Examples**

```bash
PV > Get-LocalUser -Computer DC01
```

**Parameters**

```bash
# With Argument
-Computer =          # (alias: -ComputerName)
-Identity =
-Properties =
-Server =
-Select =
-SortBy =
-OutFile =

# No Argument
-TableView
-Count
```

### `Set-DomainObject`

**Description**

Set attributes for specified domain objects in AD. Supports -Set (replace), -Append (add value), -Remove (delete value), and -Clear (remove attribute).

**Aliases**

```bash
PV > Set-ADObject
```

**Syntax**

```bash
PV > Set-DomainObject
-Append      -Clear       -Identity    -OutFile     -Remove      -SearchBase  -Server      -Set
```

**Examples**

```bash
PV > Set-DomainObject -Identity "adminuser" -Set 'servicePrincipalname=http/web.ws.local'
PV > Set-DomainObject -Identity "adminuser" -Append 'servicePrincipalname=http/web.ws.local'
PV > Set-DomainObject -Identity "adminuser" -Clear servicePrincipalname
PV > Set-DomainObject -Identity "adminuser" -Set 'servicePrincipalname=@/path/to/local/file'
```

**Parameters**

```bash
# With Argument
-Identity =          # (required)
-Set =               # (mutually exclusive with -Append, -Remove, -Clear)
-Append =            # (mutually exclusive with -Set, -Remove, -Clear)
-Remove =            # (mutually exclusive with -Set, -Append, -Clear)
-Clear =             # (mutually exclusive with -Set, -Append, -Remove)
-SearchBase =
-Server =
-OutFile =

# No Argument
```

### `Set-DomainObjectDN`

**Description**

Modify object's distinguishedName attribute as well as changing OU.

**Aliases**

```bash
PV > Set-ADObjectDN
```

**Syntax**

```bash
PV > Set-DomainObjectDN
-DestinationDN   -Identity        -OutFile         -SearchBase      -Server
```

**Examples**

```bash
PV > Set-DomainObjectDN -Identity testuser -DestinationDN "OU=IT,DC=domain,DC=local"
```

**Parameters**

```bash
# With Argument
-Identity =          # (required)
-DestinationDN =     # (required)
-SearchBase =
-Server =
-OutFile =

# No Argument
```

### `Set-DomainObjectOwner`

**Description**

Set owner of the AD object.

**Aliases**

```bash
PV > Set-ObjectOwner
```

**Syntax**

```bash
PV > Set-DomainObjectOwner
-OutFile             -PrincipalIdentity   -SearchBase          -Server              -TargetIdentity
```

**Examples**

```bash
PV > Set-DomainObjectOwner -TargetIdentity "CN=AdminSDHolder,CN=System,DC=domain,DC=local" -PrincipalIdentity lowpriv
```

**Parameters**

```bash
# With Argument
-TargetIdentity =        # (required)
-PrincipalIdentity =     # (required)
-SearchBase =
-Server =
-OutFile =

# No Argument
```

### `Set-DomainUserPassword`

**Description**

Set password for specified Domain User.

**Aliases**

None

**Syntax**

```bash
PV > Set-DomainUserPassword
-AccountPassword     -Hash                -Identity            -OldPassword         -OutFile             -Server
```

**Examples**

```bash
PV > Set-DomainUserPassword -Identity testuser -AccountPassword 'NewP@ss123!'
```

**Parameters**

```bash
# With Argument
-Identity =              # (required)
-AccountPassword =       # (required)
-OldPassword =
-Hash =
-Server =
-OutFile =

# No Argument
```

### `Set-DomainComputerPassword`

**Description**

Set password for specified Domain Computer.

**Aliases**

None

**Syntax**

```bash
PV > Set-DomainComputerPassword
-AccountPassword     -Hash                -Identity            -OldPassword         -OutFile             -Server
```

**Examples**

```bash
PV > Set-DomainComputerPassword -Identity 'COMPUTER01$' -AccountPassword 'NewP@ss123!'
```

**Parameters**

```bash
# With Argument
-Identity =              # (required)
-AccountPassword =       # (required)
-OldPassword =
-Hash =
-Server =
-OutFile =

# No Argument
```

### `Set-DomainRBCD`

**Description**

Set resource-based constrained delegation on a target identity.

**Aliases**

```bash
PV > Set-RBCD
```

**Syntax**

```bash
PV > Set-DomainRBCD
-DelegateFrom    -Identity        -OutFile         -SearchBase      -Server
```

**Examples**

```bash
PV > Set-DomainRBCD -Identity targetcomputer$ -DelegateFrom attackercomputer$
```

**Parameters**

```bash
# With Argument
-Identity =          # (required)
-DelegateFrom =      # (required)
-SearchBase =
-Server =
-OutFile =

# No Argument
```

### `Set-DomainDNSRecord`

**Description**

Set/update Domain DNS Record.

**Aliases**

None

**Syntax**

```bash
PV > Set-DomainDNSRecord
-OutFile         -RecordAddress   -RecordName      -Server          -ZoneName
```

**Examples**

```bash
PV > Set-DomainDNSRecord -RecordName test -RecordAddress 10.10.10.20
```

**Parameters**

```bash
# With Argument
-ZoneName =
-RecordName =        # (required)
-RecordAddress =     # (required)
-Server =
-OutFile =

# No Argument
```

### `Add-DomainUser`

**Description**

Add new Domain User in AD.

**Aliases**

```bash
PV > Add-ADUser
```

**Syntax**

```bash
PV > Add-DomainUser
-BaseDN      -OutFile     -Password    -Server      -UserName
```

**Examples**

```bash
PV > Add-DomainUser -UserName testuser -Password 'P@ss123!'
```

**Parameters**

```bash
# With Argument
-UserName =          # (required)
-Password =          # (required)
-BaseDN =
-Server =
-OutFile =

# No Argument
```

### `Add-DomainComputer`

**Description**

Add new Domain Computer in AD.

**Aliases**

```bash
PV > Add-ADComputer
```

**Syntax**

```bash
PV > Add-DomainComputer
-BaseDN          -ComputerName    -ComputerPass    -NoPassword      -OutFile         -Server
```

**Examples**

```bash
PV > Add-DomainComputer -ComputerName POC01 -ComputerPass Password123
```

**Parameters**

```bash
# With Argument
-ComputerName =      # (required)
-ComputerPass =      # (required if -NoPassword not used)
-BaseDN =
-Server =
-OutFile =

# No Argument
-NoPassword          # (required if -ComputerPass not used)
```

### `Add-DomainGroup`

**Description**

Add new Domain Group in AD.

**Aliases**

```bash
PV > Add-ADGroup
```

**Syntax**

```bash
PV > Add-DomainGroup
-BaseDN      -Identity    -Method      -OutFile     -Server
```

**Examples**

```bash
PV > Add-DomainGroup -Identity "TestGroup"
```

**Parameters**

```bash
# With Argument
-Identity =          # (required)
-Method =            # (ldap|samr, default: ldap)
-BaseDN =
-Server =
-OutFile =

# No Argument
```

### `Add-DomainGroupMember`

**Description**

Add new member in specified Domain Group in AD.

**Aliases**

```bash
PV > Add-GroupMember
```

**Syntax**

```bash
PV > Add-DomainGroupMember
-Identity    -Members     -OutFile     -Server
```

**Examples**

```bash
PV > Add-DomainGroupMember -Identity "Domain Admins" -Members testuser
```

**Parameters**

```bash
# With Argument
-Identity =          # (required)
-Members =           # (required)
-Server =
-OutFile =

# No Argument
```

### `Add-DomainOU`

**Description**

Add new OU object in AD.

**Aliases**

```bash
PV > Add-OU
```

**Syntax**

```bash
PV > Add-DomainOU
-BaseDN      -Identity    -OutFile     -ProtectedFromAccidentalDeletion     -Server
```

**Examples**

```bash
PV > Add-DomainOU -Identity "TestOU"
PV > Add-DomainOU -Identity "TestOU" -BaseDN "OU=IT,DC=domain,DC=local"
```

**Parameters**

```bash
# With Argument
-Identity =          # (required)
-BaseDN =
-Server =
-OutFile =

# No Argument
-ProtectedFromAccidentalDeletion
```

### `Add-DomainGPO`

**Description**

Add new GPO object in AD.

**Aliases**

```bash
PV > Add-GPO
```

**Syntax**

```bash
PV > Add-DomainGPO
-BaseDN      -Description -Identity    -LinkTo      -OutFile     -Server
```

**Examples**

```bash
PV > Add-DomainGPO -Identity "TestGPO"
PV > Add-DomainGPO -Identity "TestGPO" -LinkTo "OU=IT,DC=domain,DC=local"
```

**Parameters**

```bash
# With Argument
-Identity =          # (required)
-Description =
-LinkTo =
-BaseDN =
-Server =
-OutFile =

# No Argument
```

### `Add-DomainObjectAcl`

**Description**

Add ACE to object's DACL. Supported rights: fullcontrol, resetpassword, writemembers, dcsync, immutable.

**Aliases**

```bash
PV > Add-ObjectAcl
```

**Syntax**

```bash
PV > Add-DomainObjectAcl
-ACEType             -Inheritance         -OutFile             -PrincipalIdentity   -RightGUID           -Rights              -Server              -TargetIdentity
```

**Examples**

```bash
PV > Add-DomainObjectAcl -TargetIdentity DC01 -PrincipalIdentity attacker -Rights dcsync
PV > Add-DomainObjectAcl -TargetIdentity victim -PrincipalIdentity attacker -Rights fullcontrol
PV > Add-DomainObjectAcl -TargetIdentity targetcomp -PrincipalIdentity attackercomp -Rights RBCD
```

**Parameters**

```bash
# With Argument
-TargetIdentity =        # (required)
-PrincipalIdentity =     # (required)
-Rights =                # (fullcontrol|resetpassword|writemembers|dcsync|immutable, default: fullcontrol)
-RightGUID =
-ACEType =               # (allowed|denied, default: allowed)
-Inheritance =
-Server =
-OutFile =

# No Argument
```

### `Add-DomainDNSRecord`

**Description**

Add Domain DNS A Record.

**Aliases**

None

**Syntax**

```bash
PV > Add-DomainDNSRecord
-BaseDN          -Forest          -Legacy          -NoCache         -OutFile         -RecordAddress   -RecordName      -Server          -ZoneName
```

**Examples**

```bash
PV > Add-DomainDNSRecord -RecordName test -RecordAddress 10.10.10.10
```

**Parameters**

```bash
# With Argument
-ZoneName =
-RecordName =        # (required)
-RecordAddress =     # (required)
-Server =
-OutFile =

# No Argument
-BaseDN
-Legacy
-Forest
-NoCache
```

### `Remove-DomainUser`

**Description**

Remove specified Domain User in AD.

**Aliases**

```bash
PV > Remove-ADUser
```

**Syntax**

```bash
PV > Remove-DomainUser
-Identity    -OutFile     -Server
```

**Examples**

```bash
PV > Remove-DomainUser -Identity testuser
```

**Parameters**

```bash
# With Argument
-Identity =          # (required)
-Server =
-OutFile =

# No Argument
```

### `Remove-DomainComputer`

**Description**

Remove specified Domain Computer.

**Aliases**

```bash
PV > Remove-ADComputer
```

**Syntax**

```bash
PV > Remove-DomainComputer
-BaseDN          -ComputerName    -OutFile         -Server
```

**Examples**

```bash
PV > Remove-DomainComputer -ComputerName POC01
```

**Parameters**

```bash
# With Argument
-ComputerName =      # (required)
-BaseDN =
-Server =
-OutFile =

# No Argument
```

### `Remove-DomainObject`

**Description**

Remove specified Domain Object.

**Aliases**

```bash
PV > Remove-ADObject
```

**Syntax**

```bash
PV > Remove-DomainObject
-Identity    -OutFile     -SearchBase  -Server
```

**Examples**

```bash
PV > Remove-DomainObject -Identity testobject
```

**Parameters**

```bash
# With Argument
-Identity =          # (required)
-SearchBase =
-Server =
-OutFile =

# No Argument
```

### `Remove-DomainGroupMember`

**Description**

Remove member of a specific Domain Group.

**Aliases**

```bash
PV > Remove-GroupMember
```

**Syntax**

```bash
PV > Remove-DomainGroupMember
-Identity    -Members     -OutFile     -Server
```

**Examples**

```bash
PV > Remove-DomainGroupMember -Identity "Domain Admins" -Members testuser
```

**Parameters**

```bash
# With Argument
-Identity =          # (required)
-Members =           # (required)
-Server =
-OutFile =

# No Argument
```

### `Remove-DomainOU`

**Description**

Remove OUs or specific OU objects in AD.

**Aliases**

```bash
PV > Remove-OU
```

**Syntax**

```bash
PV > Remove-DomainOU
-DistinguishedName   -Identity            -OutFile             -Server
```

**Examples**

```bash
PV > Remove-DomainOU -Identity "TestOU"
```

**Parameters**

```bash
# With Argument
-Identity =          # (required)
-DistinguishedName =
-Server =
-OutFile =

# No Argument
```

### `Remove-DomainObjectAcl`

**Description**

Remove ACLs for specified AD object.

**Aliases**

```bash
PV > Remove-ObjectAcl
```

**Syntax**

```bash
PV > Remove-DomainObjectAcl
-ACEType             -Inheritance         -OutFile             -PrincipalIdentity   -RightGUID           -Rights              -Server              -TargetIdentity
```

**Examples**

```bash
PV > Remove-DomainObjectAcl -TargetIdentity DC01 -PrincipalIdentity attacker -Rights dcsync
```

**Parameters**

```bash
# With Argument
-TargetIdentity =        # (required)
-PrincipalIdentity =     # (required)
-Rights =                # (fullcontrol|resetpassword|writemembers|dcsync|immutable)
-RightGUID =
-ACEType =               # (allowed|denied)
-Inheritance =
-Server =
-OutFile =

# No Argument
```

### `Remove-DomainDNSRecord`

**Description**

Remove Domain DNS Record.

**Aliases**

None

**Syntax**

```bash
PV > Remove-DomainDNSRecord
-BaseDN      -Forest      -Legacy      -NoCache     -OutFile     -RecordName  -Server      -ZoneName
```

**Examples**

```bash
PV > Remove-DomainDNSRecord -RecordName test
```

**Parameters**

```bash
# With Argument
-ZoneName =
-RecordName =        # (required)
-Server =
-OutFile =

# No Argument
-BaseDN
-Legacy
-Forest
-NoCache
```

### `Disable-DomainDNSRecord`

**Description**

Disabling DNS Record by pointing to invalid address.

**Aliases**

None

**Syntax**

```bash
PV > Disable-DomainDNSRecord
-OutFile     -RecordName  -Server      -ZoneName
```

**Examples**

```bash
PV > Disable-DomainDNSRecord -RecordName test
```

**Parameters**

```bash
# With Argument
-ZoneName =
-RecordName =        # (required)
-Server =
-OutFile =

# No Argument
```

### `Restore-DomainObject`

**Description**

Restore deleted AD object from tombstone.

**Aliases**

```bash
PV > Restore-ADObject
```

**Syntax**

```bash
PV > Restore-DomainObject
-Identity    -NewName     -OutFile     -Server      -TargetPath
```

**Examples**

```bash
PV > Restore-DomainObject -Identity deleteduser
PV > Restore-DomainObject -Identity deleteduser -TargetPath "OU=Users,DC=domain,DC=local"
```

**Parameters**

```bash
# With Argument
-Identity =          # (required)
-NewName =
-TargetPath =
-Server =
-OutFile =

# No Argument
```

### `Unlock-ADAccount`

**Description**

Unlock domain accounts by modifying lockoutTime attribute.

**Aliases**

None

**Syntax**

```bash
PV > Unlock-ADAccount
-Identity    -NoCache     -OutFile     -SearchBase  -Server
```

**Examples**

```bash
PV > Unlock-ADAccount -Identity lockeduser
```

**Parameters**

```bash
# With Argument
-Identity =          # (required)
-SearchBase =
-Server =
-OutFile =

# No Argument
-NoCache
```

### `Enable-ADAccount`

**Description**

Enable a disabled AD account.

**Aliases**

None

**Syntax**

```bash
PV > Enable-ADAccount
-Identity    -NoCache     -OutFile     -SearchBase  -Server
```

**Examples**

```bash
PV > Enable-ADAccount -Identity disableduser
```

**Parameters**

```bash
# With Argument
-Identity =          # (required)
-SearchBase =
-Server =
-OutFile =

# No Argument
-NoCache
```

### `Disable-ADAccount`

**Description**

Disable an AD account.

**Aliases**

None

**Syntax**

```bash
PV > Disable-ADAccount
-Identity    -NoCache     -OutFile     -SearchBase  -Server
```

**Examples**

```bash
PV > Disable-ADAccount -Identity testuser
```

**Parameters**

```bash
# With Argument
-Identity =          # (required)
-SearchBase =
-Server =
-OutFile =

# No Argument
-NoCache
```

### `Login-As`

**Description**

Switch user context within current session.

**Aliases**

None

**Syntax**

```bash
PV > Login-As
-Domain      -Hash        -Password    -Username
```

**Examples**

```bash
PV > Login-As -Username admin -Domain domain.local -Password 'P@ss123!'
```

**Parameters**

```bash
# With Argument
-Username =
-Domain =
-Password =          # (mutually exclusive with -Hash)
-Hash =              # (mutually exclusive with -Password)

# No Argument
```

### `Clear-Cache`

**Description**

Clear LDAP query cache.

**Aliases**

None

**Syntax**

```bash
PV > Clear-Cache
```

**Examples**

```bash
PV > Clear-Cache
```

**Parameters**

```bash
# No parameters
```
