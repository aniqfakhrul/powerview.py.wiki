### `Get-ExchangeServer`

**Description**

Retrieve list of available exchange servers in the domain.

**Aliases**

None

**Syntax**

```bash
PV > Get-ExchangeServer
-Count         -Identity      -LDAPFilter    -NoCache       -NoVulnCheck   -NoWrap        -OutFile       -Properties    -Raw           -SearchBase    -Select        -Server        -SortBy        -TableView     -Where
```

**Examples**

```bash
PV > Get-ExchangeServer
PV > Get-ExchangeServer -Properties cn,serialNumber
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

### `Get-ExchangeMailbox`

**Description**

Query Exchange mailbox objects.

**Aliases**

None

**Syntax**

```bash
PV > Get-ExchangeMailbox
-Count         -Identity      -NoCache       -NoVulnCheck   -NoWrap        -OutFile       -Properties    -Raw           -SearchBase    -Select        -Server        -SortBy        -TableView     -Where
```

**Examples**

```bash
PV > Get-ExchangeMailbox
PV > Get-ExchangeMailbox -Identity administrator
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

### `Get-ExchangeDatabase`

**Description**

Query Exchange database objects.

**Aliases**

None

**Syntax**

```bash
PV > Get-ExchangeDatabase
-Count         -Identity      -NoCache       -NoVulnCheck   -NoWrap        -OutFile       -Properties    -Raw           -SearchBase    -Select        -Server        -SortBy        -TableView     -Where
```

**Examples**

```bash
PV > Get-ExchangeDatabase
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
