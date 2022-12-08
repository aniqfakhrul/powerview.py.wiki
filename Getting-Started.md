### Installation

To install Powerview.py, you can follow the steps outline below. First, use `git clone` command to to clone Powerview.py repository from Github. Then, navigate to the directory using `cd`. Finally use `python3` to install.

```
git clone https://github.com/aniqfakhrul/powerview.py.git
cd powerview.py
python3 setup.py install
```

### Authenticate

- `--use-ldap`(Port 389)

```
powerview domain.local/user:'Password123!' --dc-ip 10.10.10.10 --use-ldap
```

- `--use-ldaps` (Port 636)

```
powerview domain.local/user:'Password123!' --dc-ip 10.10.10.10 --use-ldaps
```

- `--use-gc` (Port 3268)

```
powerview domain.local/user:'Password123!' --dc-ip 10.10.10.10 --use-gc
```

- `--use-gc-ldaps` (Port 3269)

```
powerview domain.local/user:'Password123!' --dc-ip 10.10.10.10 --use-gc-ldaps
```

- `-H` (Pass the hash)

```
powerview domain.local/user -H "b38ff50264b74508085d82c69794a4d8" --dc-ip 10.10.10.10
```

- `--aes-key` 

```
Update soon
```

- `-k @ --kerberos` (Kerberos @ Pass the ccache)

```cs
# Steps to get .ccache
impacket-getTGT -dc-ip 10.10.10.10 -hashes ":b38ff50264b74508085d82c69794a4d8" domain.local/user
export KRB5CCNAME=user.ccache

# Commands
Update soon
```