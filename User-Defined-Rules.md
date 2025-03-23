## Current Built-in Rules

<!---
VULN-001 - https://www.tenable.com/indicators/ioa/I-Kerberoasting
VULN-002 - https://www.tenable.com/indicators/ioa/I-Kerberoasting
VULN-003 - https://www.tenable.com/indicators/ioe/ad/C-PASSWORD-DONT-EXPIRE
VULN-004 - https://www.tenable.com/plugins/nessus/150489
VULN-005 - https://www.cert.ssi.gouv.fr/uploads/ad_checklist.html#vuln_reversible_password
VULN-006 - https://www.tenable.com/plugins/nessus/150485
VULN-007 - https://www.tenable.com/indicators/ioe/ad/C-USER-PASSWORD
VULN-008 - https://www.tenable.com/indicators/ioe/ad/C-SLEEPING-ACCOUNTS
VULN-009 - https://www.tenable.com/plugins/nessus/150482
VULN-010 - https://www.tenable.com/plugins/nessus/57608
VULN-011 - XXXX
VULN-012 - https://docs.tenable.com/identity-exposure/on-premises/3_59/Content/User/AttackPath/AllowedToAct.htm
-->

| Vuln ID | Name | Description | Severity | Key Conditions |
|----|------|-------------|----------|----------------|
| 001 | Kerberoastable | Kerberoastable account | Medium | - Has SPN<br>- Not disabled<br>- Not a computer account<br>- AdminCount != 1 |
| 002 | Kerberoastable High Privilege | Kerberoastable high privilege account | Medium | - Has SPN<br>- AdminCount = 1<br>- Not disabled<br>- Not a computer account |
| 003 | Password Never Expires | User account with password that never expires | Medium | - DONT_EXPIRE_PASSWORD flag<br>- Is user account<br>- Not MSOL_ account |
| 004 | Password Not Required | User account with password not required | High | - PASSWD_NOTREQD flag<br>- Is user account<br>- Not disabled |
| 005 | Admin with Reversible Encryption | Admin account with reversible encryption enabled | Informational| - ENCRYPTED_TEXT_PWD_ALLOWED flag<br>- Is user account<br>- Not disabled |
| 006 | Unconstrained Delegation | Account has unconstrained delegation enabled | High | - TRUSTED_FOR_DELEGATION flag<br>- Not disabled |
| 007 | Old Password | Account with old password (>90 days) | Medium | - Password last set > 90 days<br>- Is user account<br>- Not disabled |
| 008 | Inactive Account | Inactive account (no login >30 days) | Medium | - Last logon > 30 days<br>- Is user account<br>- Not disabled |
| 009 | ASREPRoastable | User account does not require Kerberos preauthentication | High | - DONT_REQ_PREAUTH flag<br>- Is user account<br>- Not disabled |
| 010 | SMB Signing Disabled | Computer with SMB signing disabled | Medium| - Has DNS hostname<br>- Has operating system<br>- Not disabled |
| 011 | Constrained Delegation | Account configured for constrained delegation | Medium | - Has msDS-AllowedToDelegateTo<br>- Not disabled |
| 012 | Resource Based Constrained Delegation | Account vulnerable to resource-based constrained delegation | High | - Has msDS-AllowedToActOnBehalfOfOtherIdentity<br>- Not disabled |
| 013 | Empty Password | Account with empty password | Critical | - PASSWD_NOTREQD flag<br>- pwdLastSet = 0<br>- Not disabled |
| 014 | Never Logged On | Account that has never logged on | Medium | - lastLogon = 0<br>- Not disabled |
| 015 | Admin with Plain Text Password | Admin account with password stored in reversible encryption | Critical | - Member of Administrators<br>- ENCRYPTED_TEXT_PWD_ALLOWED flag<br>- Not disabled |
| 016 | DC Auth Policy | Domain Controller with weak authentication policy | High | - Is DC (primaryGroupID=516)<br>- SERVER_TRUST_ACCOUNT<br>- No AES256 support |
| 019 | Inactive Admin | Inactive administrator account | High | - Member of Domain Admins<br>- Last logon > 30 days<br>- Not default Administrator<br>- Not disabled |
| 020 | Admin Account Delegation | Admin account with delegation enabled | High | - Member of Domain Admins<br>- NOT_DELEGATED flag not set<br>- Not disabled |
| 021 | Default KRBTGT Password | KRBTGT account password may never have been changed | Critical | - Is krbtgt account<br>- Password older than 180 days |
| 022 | RODC Password Replication | Sensitive account allowed for password replication to RODCs | High | - In Allowed RODC Password Replication Group<br>- Member of Domain Admins<br>- Not disabled |
| 023 | DNS Zone Transfer | DNS zone allows zone transfers to any server | Medium | - Is dnsZone object<br>- Has allowedTransferIPs |
| 024 | Weak Certificate Template | Certificate template with vulnerable configuration | High | - Is pKICertificateTemplate<br>- msPKI-Certificate-Name-Flag = 1 |
| 025 | GPO with CPassword | Group Policy with potential cpassword attribute | High | - Is groupPolicyContainer |
| 026 | High Machine Account Quota | Domain with high machine account quota | Medium | - Is domainDNS<br>- ms-DS-MachineAccountQuota > 0 |
| 029 | Weak Password Policy | Domain with weak minimum password length | Low | - Is domainDNS<br>- minPwdLength < 8 |
| 030 | No Lockout Policy | Domain without account lockout policy | Medium | - Is domainDNS<br>- lockoutThreshold = 0 |
| 031 | Short Password Age | Domain with short maximum password age | Medium | - Is domainDNS<br>- maxPwdAge ≤ 30 days<br>- maxPwdAge ≠ 0 |
| 034 | Home Dir on SYSVOL | User with home directory on SYSVOL | High | - Is user<br>- homeDirectory contains "sysvol"<br>- Not disabled |
| 035 | Inactive Schema Admin | Inactive Schema Admins account | High | - Member of Schema Admins<br>- Last logon > 90 days<br>- Not disabled |
| 036 | Script Path in GPO | GPO with potentially malicious script path | Medium | - Is groupPolicyContainer<br>- displayName contains "script" |
| 037 | Weak SPN Configuration | Service account with weak SPN configuration | Medium | - Has MSSQL SPN<br>- Is user account<br>- Not disabled |
| 038 | DNSAdmin Privilege Escalation | User in DnsAdmins group | High | - Member of DnsAdmins<br>- Is user<br>- Not in Domain Admins<br>- Not disabled |
| 039 | Weak Password Complexity | Domain with password complexity disabled | Critical | - Is domainDNS<br>- pwdProperties missing complexity flag |
| 040 | Password Not Required + Enabled | User with PASSWORD_NOT_REQUIRED flag and enabled | Critical | - Is user<br>- Has UF_PASSWD_NOTREQD flag<br>- Account enabled |
| 041 | Multiple Risky UAC Flags | User account with multiple risky UAC settings | High | - Is user<br>- Has risky UAC flags<br>- Account enabled |
| 042 | DC Weak Crypto | Domain controller with weak cryptography | High | - Is computer<br>- Is domain controller<br>- Missing AES encryption support |
| 043 | Inactive Privileged Account | Inactive account in privileged groups | High | - Last logon > 90 days<br>- Account enabled<br>- Is user |