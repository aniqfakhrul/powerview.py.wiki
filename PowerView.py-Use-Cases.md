### Table Of Content

1. [Resource-based constrained (RBCD)](#resource-based-constrained-rbcd)

### Resource-based constrained (RBCD)

By using any compromised user/computer account credentials, use PowerView.py to check for `MachineAccountQuota`.

```cs
└─$ proxychains4 -q powerview domain.local/admin:'Password123!'@10.10.10.10
[2024-01-17 21:01:10] LDAP Signing NOT Enforced!
(LDAP)-[10.10.10.10]-[DOMAIN\admin]
PV > Get-Domain -Properties ms-DS-MachineAccountQuota
ms-DS-MachineAccountQuota     : 10
```

**References**
- https://www.thehacker.recipes/a-d/movement/kerberos/delegations/rbcd