### Modules

- `Get-Domain` 

```
PV > Get-Domain
PV > Get-Domain -Domain domain.local
PV > Get-Domain -Domain domain.local -Count
PV > Get-Domain -Properties dc,name
PV > Get-Domain -Select wellKnownObjects
PV > Get-Domain -Select 1
PV > Get-Domain -Select dc -Where 'dc contains RANGE'
PV > Get-Domain -Select dc -Where 'dc not RANGE'
```

### Interesting Modules

- Find all Domain Users with zero "badPwdCount" value (Can be use safely for password spraying)

```
Get-DomainUser -Where 'badPwdCount contains 0'
```

- View all kerberos users with their supported encryption types (Check if AES supported - Can be use with -Opsec)

```
Get-DomainUser -SPN -Select samaccountname,msDS-SupportedEncryptionTypes
```