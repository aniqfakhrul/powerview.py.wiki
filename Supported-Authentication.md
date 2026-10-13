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

> [!important]
> **Connection Behavior in PowerView**
>
> By default, if no specific flags are provided, PowerView automatically attempts to connect using the following order of preference:
>
> 1. **LDAPS (Secure LDAP)**
>    - If LDAPS is available, PowerView connects over LDAPS.  
>    - If LDAPS requires **channel binding**, it will attempt to use channel binding before failing.  
>
> 2. **LDAP (Unencrypted LDAP)**
>    - If LDAPS is not available, PowerView falls back to standard LDAP.  
>    - If the LDAP server requires **signing**, PowerView will upgrade the connection using **sign & seal** mechanisms.  
>
> 3. **Global Catalog (GC)**
>    - If neither LDAPS nor LDAP are available, PowerView makes a final attempt to connect through the **Global Catalog** service.

### Connection Flow

How PowerView establishes a session for each protocol and authentication method.

#### Overview

```mermaid
flowchart TD
    A["powerview target [flags]"] --> B["CONNECTION.__init__"]
    B --> B1["Protocol: --use-ldap / --use-ldaps / --use-gc / --use-gc-ldaps / --use-adws<br/>none given → LDAPS"]
    B --> B2["Auth method: --use-simple-auth → SIMPLE<br/>-k / --aes-key / --pfx → SASL<br/>otherwise → NTLM"]
    B1 & B2 --> C["init_ldap_session()"]

    C --> K{"-k / --aes-key?"}
    K -- yes --> K1["Target must be an FQDN<br/>(IP → dnsHostName from rootDSE)"]
    K -- no --> P
    K1 --> P

    P{"--pfx?"}
    P -- "yes + ADWS" --> PX["Error: pfx not supported over ADWS"]
    P -- yes --> SCH["init_ldap_schannel_connection<br/>LDAPS/GC-SSL: client cert in TLS handshake<br/>LDAP/GC: StartTLS + SASL EXTERNAL<br/>(no channel binding / sealing needed)"]
    P -- no --> CR

    CR{"Credentials given?"}
    CR -- "no, --relay" --> RL["Relay: HTTP server captures NTLM<br/>→ relayed LDAP/LDAPS session"]
    CR -- "no" --> AN["anonymous bind"]
    CR -- yes --> PR
    AN --> PR

    PR{"Protocol"}
    PR -- "LDAPS (636) / GC-SSL (3269)" --> T1["Attempt 1: TLS 1.2/1.3<br/>_bind(tls)"]
    T1 -- "socket / handshake error" --> T2["Attempt 2: legacy TLS 1.0<br/>_bind(tls)"]
    T2 -- "fails" --> DG["Downgrade: LDAPS → LDAP, GC-SSL → GC<br/>retry init_ldap_session()"]
    DG --> PL
    PR -- "LDAP (389) / GC (3268)" --> PL["_bind() over plain TCP"]
    PR -- "ADWS (9389)" --> AD["init_adws_session<br/>NNS (net.tcp) with NTLM or Kerberos<br/>--use-simple-auth ignored"]

    T1 --> BIND
    T2 --> BIND
    PL --> BIND
    BIND{"_bind() picks"}
    BIND -- anonymous --> BA["init_ldap_anonymous"]
    BIND -- Kerberos --> BK["init_ldap_kerberos (see Kerberos)"]
    BIND -- "NTLM / SIMPLE" --> BN["init_ldap_connection (see NTLM / SIMPLE)"]

    SCH & RL & BA & BK & BN & AD --> OK["Session ready: whoami, domain, prompt (📦 CB / 🔒 sealed)<br/>primary added to its pool → keep-alive"]
```

#### NTLM / SIMPLE

```mermaid
flowchart TD
    S["init_ldap_connection(tls)"] --> Q{"TLS (LDAPS/GC-SSL)?"}
    Q -- "yes + NTLM" --> CB["Send channel binding<br/>(unless --no-channel-binding)"]
    Q -- "no + NTLM" --> SE["Sign and seal (ENCRYPT)<br/>(unless --no-sign-and-seal)"]
    Q -- "SIMPLE" --> SP["Neither<br/>(warns: cleartext on plain LDAP)"]
    CB & SE & SP --> BD["bind()"]
    BD -- success --> OK["Session ready"]
    BD -- "80090346, CB was sent" --> R1["Retry without channel binding"]
    BD -- "80090346, ldap3 lacks CB, password auth" --> R2["Retry as SIMPLE"]
    BD -- "80090346, otherwise" --> E1["Error: CB enforced<br/>(remove --no-channel-binding)"]
    BD -- "strongerAuthRequired" --> E2["Error: signing enforced<br/>(SIMPLE on LDAP / --no-sign-and-seal)"]
    R1 & R2 --> BD
```

#### Kerberos

```mermaid
flowchart TD
    S["init_ldap_kerberos(tls)"] --> T["Get TGT/TGS<br/>KRB5CCNAME ccache, or password / hash / --aes-key"]
    T --> Q{"TLS and --no-channel-binding?"}
    Q -- yes --> FB
    Q -- no --> G["ldap3 GSSAPI bind<br/>TLS: channel binding added automatically<br/>plain: sign and seal (ENCRYPT)"]
    G -- success --> OK["Session ready"]
    G -- "socket error" --> EX["Error (no TLS 1.0 / LDAP downgrade for Kerberos)"]
    G -- "strongerAuthRequired" --> E2["Error: signing enforced"]
    G -- "other failure<br/>(e.g. macOS GSSAPI has no credential store)" --> FB["impacket SPNEGO fallback<br/>TLS: channel binding token in authenticator<br/>plain: cannot sign/seal"]
    FB -- success --> OK
    FB -- "80090346 with token" --> RT["Retry without channel binding"] --> OK
    FB -- "strongerAuthRequired on plain LDAP" --> E3["Error: fallback cannot seal<br/>(use LDAPS or MIT GSSAPI)"]
```

#### Summary

| Start option | Port | Transport | How it authenticates | Channel binding / sealing | If it fails |
|---|---|---|---|---|---|
| default / `--use-ldaps` | 636 | TLS 1.2/1.3, then TLS 1.0 | NTLM | CB ✔ | TLS 1.0, then downgrade to LDAP |
| `--use-ldap` | 389 | plain | NTLM | seal ✔ | none |
| `--use-gc-ldaps` | 3269 | TLS | NTLM | CB ✔ | TLS 1.0, then downgrade to GC |
| `--use-gc` | 3268 | plain | NTLM | seal ✔ | none |
| `--use-adws` | 9389 | NNS (net.tcp) | NTLM or Kerberos | ADWS message-level security, not LDAP CB/sealing | none |
| `-k` / `--aes-key` | as protocol | as protocol | GSSAPI, else impacket SPNEGO | TLS: CB ✔ (both paths); plain: seal only via GSSAPI | GSSAPI → SPNEGO; no downgrade |
| `--pfx` | as protocol | LDAPS/GC-SSL directly, LDAP/GC via StartTLS | client certificate (SASL EXTERNAL) | not needed: the TLS handshake carries the certificate | none |
| `--use-simple-auth` | as protocol | as protocol | SIMPLE bind (plaintext password) | none: TLS protects it; plain LDAP sends it in cleartext | same TLS fallbacks as NTLM |
| no credentials | as protocol | as protocol | anonymous, or NTLM relay with `--relay` | none | none |

After any successful bind, the primary connection is added to its own pool for keep-alive. LDAP sessions are probed with Abandon(1), and ADWS sessions with a rootDSE search capped at 5 seconds. If a probe fails, the session is marked interrupted and replaced on next use; it is never closed by the pool.

### Examples

- LDAP `--use-ldap`(Port 389)

```c
powerview domain.local/user:'Password123!'@10.10.10.10 --use-ldap
```

- LDAPS `--use-ldaps` (Port 636)

```c
powerview domain.local/user:'Password123!'@10.10.10.10 --use-ldaps
```

- Global Catalogue `--use-gc` (Port 3268)

```c
powerview domain.local/user:'Password123!'@10.10.10.10 --use-gc
```

- *Secure* Global Catalogue`--use-gc-ldaps` (Port 3269)

```c
powerview domain.local/user:'Password123!'@10.10.10.10 --use-gc-ldaps
```

- Pass the Hash `-H`

```c
powerview domain.local/user@10.10.10.10 -H "b38ff50264b74508085d82c69794a4d8" 
```

- AES Key `--aes-key` (kerberos)

```c
# aes128-cts-hmac-sha1-96
powerview domain.local/user@10.10.10.10 --aes-key "1e7b2dab87d6c796cecaf7187d9e55db"

# aes256-cts-hmac-sha1-9
powerview domain.local/user@10.10.10.10 --aes-key "22bb483611e18c5f350ae00463de646371dda29e59229a4607265fc302e873ab"
```

- `-k @ --kerberos` (Kerberos @ Pass the ccache)
> [!note]
> Kerberos authentication required full fqdn (i.e. DC01.example.com). So you might need to modify your `/etc/hosts` file and use `--use-system-nameserver` to disable hostname resolution from the domain controller (by default)
```c
# Steps to get .ccache
getTGT.py -dc-ip 10.10.10.10 -hashes ":b38ff50264b74508085d82c69794a4d8" domain.local/user
export KRB5CCNAME=user.ccache

# Commands (With .ccache)
powerview domain.local/user@10.10.10.10 -k --no-pass

# Commands (Without .ccache)
powerview domain.local/user:'Password123!'@10.10.10.10 -k
```

- Schannel `--pfx` 

```c
powerview 10.10.10.10 --pfx administrator.pfx
```

- ADWS `--use-adws`(Port 9389)

```c
powerview domain.local/user:'Password123!'@10.10.10.10 --use-adws
```