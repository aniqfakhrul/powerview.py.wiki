## What is Powerview.py?

PowerView.py is a Python implementation of the awesome [PowerView.ps1](https://github.com/PowerShellMafia/PowerSploit/blob/master/Recon/PowerView.ps1) script, which is a tool used for performing network reconnaissance and enumeration in a Windows domain.

## Interesting features

- Embeded user session
- Mini PowerView.py console to make you feel like home when using PowerView in Powershell
- Auto-completer, so no more memorizing commands
- Cross-Domain interactions (might or might not work) 
- Maybe more?

## Why not stick with the .ps1 script?

One key difference between PowerView.py and PowerView.ps1 is that PowerView.py does not rely on the Windows PowerShell interface, which is often heavily monitored by security tools. Instead, PowerView.py uses native Python libraries to perform its tasks, which makes it less likely to be detected by security tools that are looking for PowerShell-based activity.

Another advantage of using PowerView.py is that it allows users to perform their tasks in a more stealthy manner. Since PowerView.py does not rely on the PowerShell interface, it can be run in a way that is less likely to be noticed by security tools or other users on the network. This makes it a useful tool for conducting network reconnaissance and enumeration without drawing unwanted attention.

Overall, PowerView.py is a valuable tool for performing network reconnaissance and enumeration in a Windows domain, and it offers several advantages over PowerView.ps1, including a lower likelihood of detection by security tools and a more stealthy execution.

### Installation

To install Powerview.py, you can follow the steps outline below. First, use `git clone` command to to clone Powerview.py repository from Github. Then, navigate to the directory using `cd`. Finally use `python3` to install.

```c
git clone https://github.com/aniqfakhrul/powerview.py.git
cd powerview.py
python3 setup.py install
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