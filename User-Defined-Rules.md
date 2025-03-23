## Current Built-in Rules

| ID | Name | Description | Severity | Key Conditions |
|----|------|-------------|----------|----------------|
| VULN-001 | Kerberoastable | Kerberoastable account | Medium | - Has SPN<br>- Not disabled<br>- Not a computer account<br>- AdminCount != 1 |
| VULN-001 | Kerberoastable High Privilege | Kerberoastable high privilege account | Medium | - Has SPN<br>- AdminCount = 1<br>- Not disabled<br>- Not a computer account |
| VULN-002 | Password Never Expires | User account with password that never expires | Low | - DONT_EXPIRE_PASSWORD flag<br>- Is user account<br>- Not MSOL_ account |
| VULN-003 | Password Not Required | User account with password not required | High | - PASSWD_NOTREQD flag<br>- Is user account<br>- Not disabled |
| VULN-004 | Admin with Reversible Encryption | Admin account with reversible encryption enabled | High | - ENCRYPTED_TEXT_PWD_ALLOWED flag<br>- Is user account<br>- Not disabled |
| VULN-005 | Unconstrained Delegation | Account has unconstrained delegation enabled | High | - TRUSTED_FOR_DELEGATION flag<br>- Not disabled |
| VULN-006 | Old Password | Account with old password (>90 days) | Medium | - Password last set > 90 days<br>- Is user account<br>- Not disabled |
| VULN-007 | Inactive Account | Inactive account (no login >30 days) | Low | - Last logon > 30 days<br>- Is user account<br>- Not disabled |
| VULN-009 | ASREPRoastable | User account does not require Kerberos preauthentication | High | - DONT_REQ_PREAUTH flag<br>- Is user account<br>- Not disabled |
| VULN-010 | SMB Signing Disabled | Computer with SMB signing disabled | High | - Has DNS hostname<br>- Has operating system<br>- Not disabled |
| VULN-011 | Constrained Delegation | Account configured for constrained delegation | Medium | - Has msDS-AllowedToDelegateTo<br>- Not disabled |
| VULN-012 | Resource Based Constrained Delegation | Account vulnerable to resource-based constrained delegation | High | - Has msDS-AllowedToActOnBehalfOfOtherIdentity<br>- Not disabled |
| VULN-013 | Empty Password | Account with empty password | Critical | - PASSWD_NOTREQD flag<br>- pwdLastSet = 0<br>- Not disabled |
| VULN-014 | Never Logged On | Account that has never logged on | Medium | - lastLogon = 0<br>- Not disabled |
| VULN-015 | Admin with Plain Text Password | Admin account with password stored in reversible encryption | Critical | - Member of Administrators<br>- ENCRYPTED_TEXT_PWD_ALLOWED flag<br>- Not disabled |
| VULN-016 | DC Auth Policy | Domain Controller with weak authentication policy | High | - Is DC (primaryGroupID=516)<br>- SERVER_TRUST_ACCOUNT<br>- No AES256 support |
| VULN-019 | Inactive Admin | Inactive administrator account | High | - Member of Domain Admins<br>- Last logon > 30 days<br>- Not default Administrator<br>- Not disabled |
| VULN-020 | Admin Account Delegation | Admin account with delegation enabled | High | - Member of Domain Admins<br>- NOT_DELEGATED flag not set<br>- Not disabled |
| VULN-021 | Default KRBTGT Password | KRBTGT account password may never have been changed | Critical | - Is krbtgt account<br>- Password older than 180 days |
| VULN-022 | RODC Password Replication | Sensitive account allowed for password replication to RODCs | High | - In Allowed RODC Password Replication Group<br>- Member of Domain Admins<br>- Not disabled |