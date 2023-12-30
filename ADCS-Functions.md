### `Get-DomainCATemplate` 

**Description**

Query for available CA templates. Supports filtering for vulnerable template.

**Aliases**

```bash
PV > Get-CATemplate
```

**Syntax**

```bash
PV > Get-DomainCATemplate
-Count         -Enabled       -NoWrap        -Properties    -SearchBase    -Vulnerable    
-Domain        -Identity      -OutFile       -ResolveSIDs   -Select        -Where
```

**Examples**

```bash
PV > Get-DomainCATemplate -Domain domain.local 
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

### `Get-DomainCA`

**Description**

Query for Certificate Authority(CA)

**Aliases**

```bash
PV > Get-CA
```

**Syntax**

```bash
PV > Get-DomainCA 
-CheckWebEnrollment   -Domain               -OutFile              -Select               -Where                
-Count                -NoWrap               -Properties           -TableView
```

**Examples**

```bash
PV > Get-DomainCA -Domain domain.local 
PV > Get-DomainCA -CheckWebEnrollment
```

**Parameters**

```bash
# With Argument
-Domain =
-OutFile =
-Select =
-Where =
-Properties =

# No Argument
-CheckWebEnrollment =
-NoWrap =                                   
-Count =                                       
-TableView =
```

### `Remove-DomainCATemplate`

**Description**

Remove specified Domain CA Template

**Aliases**

```bash
PV > Remove-CATemplate
```

**Syntax**

```bash
PV > Remove-DomainCATemplate
-Count        -Domain       -Identity     -NoWrap       -OutFile      -Properties   -SearchBase   -Select       -Where
```

**Examples**

```bash
PV > Remove-DomainCATemplate -Identity Temp-CATemplate
```

**Parameters**

```bash
# With Argument
-Domain =
-Identity =
-OutFile =
-Properties =
-SearchBase =
-Select =  
-Where =

# No Argument
-Count =                    
-NoWrap =                
```

### `Set-DomainCATemplate`

**Description**

Modify domain object's attributes of a CA Template

**Aliases**

```bash
PV > Set-CATemplate
```

**Syntax**

```bash
PV > Set-DomainCATemplate 
-Append     -Clear      -Domain     -Identity   -OutFile    -Set
```

**Examples**

```bash
PV > Set-DomainCATemplate -Identity Temp-CATemplate -Clear pKIExtendedKeyUsage
PV > Set-DomainCATemplate -Identity Temp-CATemplate -Set 'pKIExtendedKeyUsage=Client Authentication'
PV > Set-DomainCATemplate -Identity Temp-CATemplate -Set 'pKIExtendedKeyUsage=Client Authentication,Server Authentication'
PV > Set-DomainCATemplate -Identity Temp-CATemplate -Append 'pKIExtendedKeyUsage=Server Authentication'
```

**Parameters**

```bash
# With Argument
-Append
-Clear
-Domain     
-Identity   
-OutFile    
-Set

# No Argument
```

### `Add-DomainCATemplate`

**Description**

Add new Domain CA Template

**Aliases**

```bash
PV > Add-CATemplate
```

**Syntax**

```bash
-DisplayName   -Domain        -Duplicate     -Name          -NoWrap
```

**Examples**

```bash
PV > Add-DomainCATemplate 
-DisplayName   -Domain        -Duplicate     -Name          -NoWrap
```

**Parameters**

```bash
# With Argument
-DisplayName
-Domain        
-Duplicate     
-Name

# No Argument      
-NoWrap
```

### `Add-DomainCATemplateAcl`

**Description**
Add ACL to a certificate template. Supported rights so far are All, Enroll, Write

**Aliases**

```bash
PV > Add-CATemplateAcl
```

**Syntax**

```bash
PV > Add-DomainCATemplateAcl 
-Domain              -OutFile             -PrincipalIdentity   -Rights              -Template
```

**Examples**

```bash

```

**Parameters**

```bash
# With Argument
-Domain              
-OutFile             
-PrincipalIdentity   
-Rights              
-Template

# No Argument
```