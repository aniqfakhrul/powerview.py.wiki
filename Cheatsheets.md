- Find all Domain Users with zero "badPwdCount" value (Can be use safely for password spraying)

```cs
Get-DomainUser -Where 'badPwdCount contains 0'
```

- View all kerberos users with their supported encryption types (Check if AES supported - Can be use with -Opsec)

```cs
Get-DomainUser -SPN -Select samaccountname,msDS-SupportedEncryptionTypes
```