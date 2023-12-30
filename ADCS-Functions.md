### Get-DomainCATemplate

**Description**

Query for available CA templates. Supports filtering for vulnerable template.

**Syntax**

```cs
PV > Get-DomainCATemplate
-Count         -Enabled       -NoWrap        -Properties    -SearchBase    -Vulnerable    
-Domain        -Identity      -OutFile       -ResolveSIDs   -Select        -Where
```

**Examples**

```cs
PV > Get-DomainCATemplate -Vulnerable -ResolveSIDs
PV > Get-DomainCATemplate -Vulnerable -ResolveSIDs -OutFile vulnerable-CA.txt
```

**Parameters**

```cs
-Count = 
-Enabled =
-NoWrap =
-Properties = 
-SearchBase = 
-Vulnerable = 
-Domain = 
-Identity = 
-OutFile =
-ResolveSIDs =   
-Select =
-Where =
```

### Get-DomainCA

### Remove-DomainCATemplate

### Set-DomainCATemplate

### Add-DomainCATemplate

### Add-DomainCATemplateAcl