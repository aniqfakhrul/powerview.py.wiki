### Supported Authentication

|       Authentication        |        Flags          |         Port         |         Supported         |
| :-------------------------: | :---------------------: | :----------------: | :-----------------------: |
| `LDAP`                      |    `--use-ldap`         |        `389`       |           ✔️              |
| `LDAP`                      |    `--use-ldaps`         |        `636`       |           ✔️              |
| `LDAP GC`                      |    `--use-gc`         |        `3268`       |           ✔️              |
| `LDAPS GC`                      |    `--use-gc-ldaps`         |        `3269`       |           ✔️              |
| `Pass The Hash`                      |    `-H`         |        `XXXX`       |           ✔️              |
| `AES`                      |    `--aes-key`         |        `XXXX`       |           ✔️              |
| `Kerberos`                      |    `--kerberos`, `-k`         |        `XXXX`       |           ✔️              |
| `PFX`                      |    `--pfx`         |        `XXXX`       |           ✔️              |
| `ADWS`                      |    `--use-adws`         |        `9389`       |           ✔️              |
| `XXXX`                      |    `XXXX`         |        `XXXX`       |           ❌          |

### Examples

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

```c
powerview 10.10.10.10 --pfx administrator.pfx
```

- `--use-adws`(Port 9389)

```c
powerview domain.local/user:'Password123!'@10.10.10.10 --use-adws
```