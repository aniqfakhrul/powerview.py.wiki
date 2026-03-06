### `Get-DomainTrust`

**Description**

Query all Domain Trusts.

**Aliases**

None

**Syntax**

```bash
PV > Get-DomainTrust
-Count         -Identity      -LDAPFilter    -NoCache       -NoVulnCheck   -NoWrap        -OutFile       -Properties    -Raw           -SearchBase    -Select        -Server        -SortBy        -TableView     -Where
```

**Examples**

```bash
PV > Get-DomainTrust
PV > Get-DomainTrust -Properties trustDirection,trustPartner
```

**Parameters**

```bash
# With Argument
-Identity =
-LDAPFilter =
-Properties =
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

### `Get-DomainTrustKey`

**Description**

Query domain trust keys and information.

**Aliases**

```bash
PV > Get-TrustKey
```

**Syntax**

```bash
PV > Get-DomainTrustKey
-Count         -Identity      -NoCache       -NoVulnCheck   -NoWrap        -OutFile       -Properties    -Raw           -SearchBase    -Select        -Server        -SortBy        -TableView     -Where
```

**Examples**

```bash
PV > Get-DomainTrustKey
```

**Parameters**

```bash
# With Argument
-Identity =
-Properties =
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

### `Get-DomainForeignUser`

**Description**

Query users who are in groups outside of the user's domain.

**Aliases**

```bash
PV > Find-ForeignUser
```

**Syntax**

```bash
PV > Get-DomainForeignUser
-Count         -LDAPFilter    -NoWrap        -OutFile       -Select        -Server        -SortBy        -TableView     -Where
```

**Examples**

```bash
PV > Get-DomainForeignUser
```

**Parameters**

```bash
# With Argument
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
```

### `Get-DomainForeignGroupMember`

**Description**

Query groups with users outside of group's domain and look for foreign members.

**Aliases**

```bash
PV > Find-ForeignGroup
```

**Syntax**

```bash
PV > Get-DomainForeignGroupMember
-Count         -LDAPFilter    -NoWrap        -OutFile       -Select        -Server        -SortBy        -TableView     -Where
```

**Examples**

```bash
PV > Get-DomainForeignGroupMember
```

**Parameters**

```bash
# With Argument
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
```
