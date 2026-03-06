### `Get-DomainGMSA`

**Description**

Query for Group Managed Service Accounts (gMSA) and retrieve their password blobs.

**Aliases**

```bash
PV > Get-GMSA
```

**Syntax**

```bash
PV > Get-DomainGMSA
-Count         -Identity      -LDAPFilter    -NoCache       -NoVulnCheck   -NoWrap        -OutFile       -Properties    -Raw           -SearchBase    -Select        -Server        -SortBy        -TableView     -Where
```

**Examples**

```bash
PV > Get-DomainGMSA
PV > Get-DomainGMSA -Identity gmsaaccount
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

### `Add-DomainGMSA`

**Description**

Create a new Group Managed Service Account (gMSA) in the domain.

**Aliases**

```bash
PV > Add-GMSA
```

**Syntax**

```bash
PV > Add-DomainGMSA
-BaseDN        -DNSHostName   -Identity      -NoWrap        -OutFile       -PrincipalsAllowedToRetrieveManagedPassword -Server
```

**Examples**

```bash
PV > Add-DomainGMSA -Identity newgmsa -PrincipalsAllowedToRetrieveManagedPassword "Domain Admins"
```

**Parameters**

```bash
# With Argument
-Identity = (required)
-PrincipalsAllowedToRetrieveManagedPassword =
-DNSHostName =
-BaseDN =
-Server =
-OutFile =

# No Argument
-NoWrap
```

### `Remove-DomainGMSA`

**Description**

Delete an existing Group Managed Service Account from the domain.

**Aliases**

```bash
PV > Remove-GMSA
```

**Syntax**

```bash
PV > Remove-DomainGMSA
-Identity      -OutFile       -SearchBase    -Server
```

**Examples**

```bash
PV > Remove-DomainGMSA -Identity oldgmsa
```

**Parameters**

```bash
# With Argument
-Identity = (required)
-SearchBase =
-Server =
-OutFile =

# No Argument
```

### `Get-DomainDMSA`

**Description**

Query for Delegated Managed Service Accounts (dMSA).

**Aliases**

```bash
PV > Get-DMSA
```

**Syntax**

```bash
PV > Get-DomainDMSA
-Count         -Identity      -LDAPFilter    -NoCache       -NoVulnCheck   -NoWrap        -OutFile       -Properties    -Raw           -SearchBase    -Select        -Server        -SortBy        -TableView     -Where
```

**Examples**

```bash
PV > Get-DomainDMSA
PV > Get-DomainDMSA -Identity dmsaaccount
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

### `Add-DomainDMSA`

**Description**

Create a new Delegated Managed Service Account (dMSA) in the domain.

**Aliases**

```bash
PV > Add-DMSA
```

**Syntax**

```bash
PV > Add-DomainDMSA
-BaseDN        -DNSHostName   -Hidden        -Identity      -NoWrap        -OutFile       -PrincipalsAllowedToRetrieveManagedPassword -Server        -SupersededAccount
```

**Examples**

```bash
PV > Add-DomainDMSA -Identity newdmsa
PV > Add-DomainDMSA -Identity newdmsa -SupersededAccount victimuser
```

**Parameters**

```bash
# With Argument
-Identity = (required)
-SupersededAccount =
-PrincipalsAllowedToRetrieveManagedPassword =
-DNSHostName =
-BaseDN =
-Server =
-OutFile =

# No Argument
-Hidden
-NoWrap
```

### `Remove-DomainDMSA`

**Description**

Delete an existing Delegated Managed Service Account from the domain.

**Aliases**

```bash
PV > Remove-DMSA
```

**Syntax**

```bash
PV > Remove-DomainDMSA
-Identity      -OutFile       -SearchBase    -Server
```

**Examples**

```bash
PV > Remove-DomainDMSA -Identity olddmsa
```

**Parameters**

```bash
# With Argument
-Identity = (required)
-SearchBase =
-Server =
-OutFile =

# No Argument
```
