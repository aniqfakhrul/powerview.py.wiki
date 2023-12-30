### Get-DomainCATemplate

**Description**

Query for available CA templates. Supports filtering for vulnerable template.

**Syntax**

```bash
PV > Get-DomainCATemplate
-Count         -Enabled       -NoWrap        -Properties    -SearchBase    -Vulnerable    
-Domain        -Identity      -OutFile       -ResolveSIDs   -Select        -Where
```

**Examples**

```bash
PV > Get-DomainCATemplate -Vulnerable -ResolveSIDs
PV > Get-DomainCATemplate -Vulnerable -ResolveSIDs -Properties cn,Vulnerable
PV > Get-DomainCATemplate -Vulnerable -ResolveSIDs -OutFile vulnerable-CA.txt

```

**Parameters**

```bash
# With Argument
-Select =
-Where =
-OutFile =
-Identity = 
-Domain = 
-SearchBase = 
-Properties = 

# No Argument
-Count = 
-Enabled =
-NoWrap =
-Vulnerable = 
-ResolveSIDs =   
```

### Get-DomainCA

### Remove-DomainCATemplate

### Set-DomainCATemplate

### Add-DomainCATemplate

### Add-DomainCATemplateAcl