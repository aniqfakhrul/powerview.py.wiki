## What is Powerview.py?

PowerView.py is a Python implementation of the awesome [PowerView.ps1](https://github.com/PowerShellMafia/PowerSploit/blob/master/Recon/PowerView.ps1) script. Most of the modules used in PowerView are available here ( some of the flags are changed ). Main goal is to achieve interactive session without having to repeatedly authenticate to ldap.

## Interesting features

* Embeded user session
* Binding with multiple protocols (ldap, ldaps, gc, gc-ssl), trial and error approach. SSL connection is prioritized.
* Mini Powerview.py console to make you feel like home when using PowerView.ps1
* Auto-completer, so no more remembering commands
* Cross-Domain interactions (might or might not work)
* Check if current user has Domain Admin or adminCount attribute set to 1
* Table format feature mirroring the output style of PowerShell's `Format-Table`.
* Unlock locked ad accounts
* _Maybe more?_

## Why not stick with the .ps1 script?

1. Detections

As most of yall know, _PowerView.ps1_ is highly likely to get detected by Defender or AV vendors once downloaded onto the PC. An offensive tool to get detected by AV is a red flag during engagement. Maybe some of you thinking, why not just bypass AMSI and import the script undetected? Well, some of the big companies normally have EDR installed on most endpoints and EDRs are normally hook amsi patching and also most likely would get detected during AMSI patching. So, PowerView.py FTW!

2. Proxy with ease

Running LDAP query tools through proxies (i.e. SOCKS) is quite overwhelming since it requires a lot of stuffs needed to be installed (i.e. Proxyfier). I dont think windows can support proxychains just yet (at least not on top of my head). Since powerview.py is just a python tool, wrapping it with proxychains is definitely possible. Used it most of the time and it worked like a charm!

### Installation

Since powerview.py now supports Channel Binding, [gssapi](https://github.com/sigmaris/python-gssapi) is part of the dependencies which requires `libkrb5-dev` apt package.

**[EASY] Run install.sh**

```c
curl -L poweview.sh | sh
```

_or_

**Manual (pip3)**

```c
git clone https://github.com/aniqfakhrul/powerview.py
cd powerview.py
sudo apt install libkrb5-dev
sudo pip3 install .
```

### Authenticate

- `--use-ldap`(Port 389)

```c
powerview domain.local/user:'Password123!'@10.10.10.10 --use-ldap
```

- `--use-ldaps` (Port 636)

```c
powerview domain.local/user:'Password123!'@10.10.10.10 --use-ldaps
```

- `--use-gc` (Port 3268)

```c
powerview domain.local/user:'Password123!'@10.10.10.10 --use-gc
```

- `--use-gc-ldaps` (Port 3269)

```c
powerview domain.local/user:'Password123!'@10.10.10.10 --use-gc-ldaps
```

- `-H` (Pass the hash)

```c
powerview domain.local/user@10.10.10.10 -H "b38ff50264b74508085d82c69794a4d8" 
```

- `--aes-key` 

```c
# aes128-cts-hmac-sha1-96
powerview domain.local/user@10.10.10.10 --aes-key "1e7b2dab87d6c796cecaf7187d9e55db"

# aes256-cts-hmac-sha1-9
powerview domain.local/user@10.10.10.10 --aes-key "22bb483611e18c5f350ae00463de646371dda29e59229a4607265fc302e873ab"
```

- `-k @ --kerberos` (Kerberos @ Pass the ccache)

```c
# Steps to get .ccache
impacket-getTGT -dc-ip 10.10.10.10 -hashes ":b38ff50264b74508085d82c69794a4d8" domain.local/user
export KRB5CCNAME=user.ccache

# Commands (With .ccache)
powerview domain.local/user@10.10.10.10 -k --no-pass

# Commands (Without .ccache)
powerview domain.local/user:'Password123!'@10.10.10.10 -k
```

- `--pfx` 

### Others

- `--debug` (Enable debug output)

```c
# Commands
powerview domain.local/user:'Password123!'@10.10.10.10 --debug

# Sample Output
DEBUG:root:Impacket Library Installation Path: /usr/local/lib/python3.9/dist-packages/impacket
DEBUG:root:No protocol provided. Trying LDAPS
DEBUG:root:Connecting to 10.10.10.10 Port: 636, SSL: True
DEBUG:root:LDAP Signing NOT Enforced!
DEBUG:root:Bind SUCCESS!
DEBUG:root:[Get-Domain] LDAP search filter: (objectClass=domain)
```

- `--version`

```c
# Commands
powerview --version

# Sample Output
Powerview.py v1.5.9 (2023) - by Aniq Fakhrul, Ali Radzali
```

- Find all Domain Users with zero "badPwdCount" value (Can be use safely for password spraying)

```
Get-DomainUser -Where 'badPwdCount contains 0'
```

- View all kerberos users with their supported encryption types (Check if AES supported - Can be use with -Opsec)

```
Get-DomainUser -SPN -Select samaccountname,msDS-SupportedEncryptionTypes
```