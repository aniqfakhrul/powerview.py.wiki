# LDAP Obfuscation

## Overview

PowerView.py ships an in-tree port of [ldapx](https://github.com/Macmod/ldapx) (pinned to upstream `7d6339a`, v1.3.5) to obfuscate LDAP operations while preserving their intent. The middlewares rewrite search filters, base DNs and attribute lists using composable chain codes, so the same query looks different on every run and is harder to signature.

The obfuscation is applied to the LDAP request message itself, right before it is encoded and sent, which is the same place the ldapx proxy works on. Running `--obfuscate` is therefore equivalent to running PowerView behind `ldapx` with the same chains, without a proxy:

- Every search is covered, including the RootDSE and schema reads made while binding and any search issued by internal modules.
- It works with every transport and authentication method: LDAPS with channel binding, LDAP with sign and seal, NTLM and Kerberos. No credentials are handed to a third party.
- The values reach the domain controller exactly as the middlewares produced them (leading zeros, OID attribute names, spacing and garbage clauses are not normalized away).

```mermaid
flowchart LR
    A["PowerView command"] --> B["ldap3 builds the request"]
    B --> C["ldapx middlewares<br/>filter / baseDN / attributes"]
    C --> D["encode, sign / seal"]
    D --> E["Domain Controller"]
```

## Enabling Obfuscation

### Via CLI

Pass `--obfuscate` to use the default chains:

```bash
powerview range.net/lowpriv:Password123@192.168.86.192 --obfuscate
```

Give `--obfuscate` a value to choose the filter chain, and use the other flags to choose the remaining chains:

```bash
powerview range.net/lowpriv:Password123@192.168.86.192 --obfuscate CZXANDR --obfuscate-basedn WCX --obfuscate-attrlist CRD
```

Middleware options and write operations are opt-in:

```bash
powerview range.net/lowpriv:Password123@192.168.86.192 --obfuscate \
  --obfuscate-option FiltCaseProb=0.9 \
  --obfuscate-attrentries CR --obfuscate-ops search,modify,add
```

| Flag | Default with `--obfuscate` | Description |
|------|---------------------------|-------------|
| `--obfuscate [CHAIN]` | `CZNDR` | Enables obfuscation. The optional value is the filter chain |
| `--obfuscate-basedn CHAIN` | `CX` | BaseDN chain, also applied to the target DN of modify, delete, modifyDN and compare |
| `--obfuscate-attrlist CHAIN` | `CR` | Requested attributes chain |
| `--obfuscate-attrentries CHAIN` | none | Attribute names of add and modify operations |
| `--obfuscate-option KEY=VALUE` | upstream defaults | Middleware option, repeatable. See [Middleware Options](#middleware-options) |
| `--obfuscate-ops OPS` | `search` | Comma-separated operations to obfuscate: `search,modify,add,delete,modifydn,compare` |

> [!NOTE]
> - Without any of these flags nothing is obfuscated.
> - The defaults in the table only apply when `--obfuscate` is given. Passing a single chain flag on its own (for example `--obfuscate-basedn W`) enables only that chain, as upstream ldapx does.
> - `--obfuscate-option` and `--obfuscate-ops` only tune obfuscation that is already enabled by `--obfuscate` or a chain flag.
> - Chains and options are validated at startup with upstream's rules, so an unknown code, an invalid BaseDN combination or a missing required option is reported instead of being ignored.

### Via Web API

The `obfuscate` setting of [`POST /api/set/settings`](https://github.com/aniqfakhrul/powerview.py/wiki/API-Documentation) toggles obfuscation for the active session and its pooled connections:

| Value | Effect |
|-------|--------|
| `false` | Disables obfuscation |
| `true` | Keeps the active chains, or enables the default chains when obfuscation is off |
| `"CZND"` | Enables the given filter chain with the default BaseDN and attribute chains |

An invalid chain returns `400` with the validation error.

## What Gets Obfuscated

| Target | Flag | Applies to |
|--------|------|------------|
| **Filter** | `--obfuscate` | Search filters (and the assertion of a compare, when it stays a single equality) |
| **BaseDN** | `--obfuscate-basedn` | Search base, and the target DN of modify, delete, modifyDN, compare and add |
| **Attributes** | `--obfuscate-attrlist` | Attributes requested by a search |
| **Attribute entries** | `--obfuscate-attrentries` | Attribute names of add and modify operations |

Each letter in a chain applies one middleware, from left to right. Only searches are obfuscated by default; enable the other operations with `--obfuscate-ops`.

## Filter Chain Codes

Examples use real output of the port.

| Code | Middleware | Input | Output |
|------|------------|-------|--------|
| `C` | Case | `(sAMAccountName=Administrator)` | `(sAMAcCounTNAMe=ADmiNIStratOR)` |
| `Z` | PrependZeros | `(samAccountType=805306368)` | `(samAccountType=000805306368)` |
| `N` | NamesToANR | `(sAMAccountName=Administrator)` | `(aNR==Administrator)` |
| `D` | DblNegBool | `(sAMAccountName=Administrator)` | `(!(!(sAMAccountName=Administrator)))` |
| `M` | DeMorganBool | `(&(a=1)(b=2))` | `(!(\|(!(a=1))(!(b=2))))` |
| `R` | ReorderBool | `(&(a=1)(b=2))` | `(&(b=2)(a=1))` |
| `B` | AddBool | `(&(a=1)(b=2))` | `(&(&(\|(&(a=1)(b=2)))))` |
| `A` | EqApproxMatch | `(sAMAccountName=Administrator)` | `(sAMAccountName~=Administrator)` |
| `x` | EqExtensible | `(sAMAccountName=Administrator)` | `(sAMAccountName:=Administrator)` |
| `s` | SubstringSplit | `(sAMAccountName=Administrator)` | `(sAMAccountName=Administr*ator)` |
| `O` | OIDAttribute | `(sAMAccountName=Administrator)` | `(oID.0001.002.0000840.0113556.01.04.000221   =Administrator)` |
| `X` | HexValue | `(memberOf=CN=Domain Admins,CN=Users,...)` | `(memberOf=CN=D\6f\6da\69\6e\20\41\64\6d\69\6e\73,CN=U\73\65\72s,...)` |
| `S` | Spacing | `(memberOf=CN=Domain Admins,CN=Users,...)` | `(memberOf=   CN=Domain Admins,CN=    Users,...)` |
| `T` | ReplaceTautologies | `(objectClass=*)` | `(\|(!(msradiusservicetype:1.2.840.113556.1.4.803:=2571836931))(msradiusservicetype:1.2.840.113556.1.4.803:=2571836931))` |
| `G` | Garbage | `(cn=admin)` | `(\|(cn=admin)(Yq49DQ=uQFIuE)(kxxNAG~=OUY0Qb)(tAtjL0:pTOOn9:=cLLpuO))` |
| `t` | TimestampGarbage | `(whenCreated>=20240101000000.0Z)` | `(whenCreated>=20240101000000.0ZbYq49ZDQuQFI)` |
| `b` | ExactBitwiseBreakout | `(userAccountControl=512)` | `(&(userAccountControl:1.2.840.113556.1.4.803:=512)(!(userAccountControl:1.2.840.113556.1.4.804:=4294966783)))` |
| `d` | BitwiseDecomposition | `(userAccountControl:1.2.840.113556.1.4.803:=66048)` | `(&(userAccountControl:1.2.840.113556.1.4.803:=512)(userAccountControl:1.2.840.113556.1.4.803:=65536))` |
| `I` | EqInclusion | `(cn=krbtgt)` | `(&(cn>=krbtgs)(cn<=krbtgu)(!(cn=krbtgs))(!(cn=krbtgu)))` |
| `E` | EqExclusion | `(cn=krbtgt)` | `(&(cn=*)(!(cn<=krbtgs))(!(cn>=krbtgu)))` |
| `n` | ANRGarbageSubstring | `(aNR==jdoe)` | `(aNR==jdoe*bYq)` |
| `P` | DNAttributesNoise | `(userAccountControl:1.2.840.113556.1.4.803:=2)` | `(userAccountControl:dn:1.2.840.113556.1.4.803:=2)` |
| `L` | TransitiveEval | `(memberOf=CN=Domain Admins,...)` | `(memberOf:1.2.840.113556.1.4.1941:=CN=Domain Admins,...)` |
| `F` | ObjectCategoryForm | `(objectCategory=user)` | `(objectCategory=CN=Person,CN=Schema,CN=Configuration,DC=wonka,DC=lab)` |
| `U` | IgnorableUnicode | `(cn=Domain Admins)` | `(cn=D<U+08F9>oma<U+1AD8>in<U+1AB4> Ad<U+1DCF>m<U+2069>ins)` |
| `W` | AltSpace | `(cn=Domain Admins)` | `(cn=Domain<U+1680>Admins)` |
| `K` | SortKeyFold | `(cn=Administrator)` | `(cn=A㍷iɲİꜱȾŕatoＲ)` |

**Default `CZNDR`** on `(&(samAccountType=805306368)(sAMAccountName=Administrator))`:
```
(&(!(!(aNR==ADmiNIStratOR)))(!(!(sAmaccOuntTyPE=00805306368))))
```

> [!NOTE]
> `F` requires `--obfuscate-option FiltObjCategoryRootDN=DC=...` (the forest root DN). `Z`, `I`, `E`, `b` and `S` act on numeric, SID, string and DN values according to the attribute's syntax, so chain order matters: for example `OZ` converts names to OIDs first, which leaves `Z` nothing to recognize.

## BaseDN Chain Codes

| Code | Middleware | Output for `DC=wonka,DC=lab` |
|------|------------|------------------------------|
| `C` | Case | `DC=wonKa,dC=LAb` |
| `X` | HexValue | `DC=w\6f\6ek\61,DC=\6c\61\62` |
| `S` | Spacing | `DC=wonka,DC=lab   ` |
| `Q` | DoubleQuotes | `DC="wonka",DC="lab"` |
| `O` | OIDAttribute | `oID.0000.009.00002342.019200300.0100.01.00025   =wonka,oID.00.09.002342.00019200300.000100.00001.025 =lab` |
| `W` | WKGUIDFormat | `CN=Users,DC=wonka,DC=lab` → `<WKGUID=a9d1ca15768811d1aded00c04fd8d5cd,DC=wonka,DC=lab>` |
| `N` | IgnorableUnicode | Inserts code points AD ignores into the RDN values |
| `A` | AltSpace | Replaces spaces in RDN values with alternative Unicode spaces |
| `K` | SortKeyFold | `CN=Domain Admins,...` → `CN=DǬmậ㏌ A㍷㏌Ṣ,DC=won㎄,DC=ℓⱭb` |
| `U` | GUIDFormat | `<GUID=...>`, requires `BDNGuid` |
| `I` | SIDFormat | `<SID=...>`, requires `BDNSid` |

`W` keeps the domain DN inside the form, so the middlewares after it still apply to that part: `WCX` turns `CN=Users,DC=wonka,DC=lab` into `<WKGUID=a9d1ca15768811d1aded00c04fd8d5cd,DC=\77o\6e\4ba,dC=\4cAb>`. `W` may only be preceded by `C`, and `U`/`I` must be the only code in the chain, because they replace the base with a different object reference.

## Attribute List Chain Codes

Using `['sAMAccountName', 'memberOf', 'description']`:

| Code | Middleware | Output |
|------|------------|--------|
| `C` | Case | `['sAMaccOuntNaME', 'mEMberOf', 'descRiPtioN']` |
| `R` | ReorderList | `['memberOf', 'sAMAccountName', 'description']` |
| `D` | Duplicate | `['sAMAccountName', 'memberOf', 'memberOf', 'description', 'description']` |
| `O` | OIDAttribute | `['oID.0001.002.0000840.0113556.01.04.000221   ', ...]` |
| `G` | GarbageNonExisting | `[..., 'bYq49D', 'QuQFIu', 'EMkxxN']` |
| `g` | GarbageExisting | `[..., 'frsmemberreferencebl', 'msds-approx-immed-subordinates', 'pkiexpirationperiod']` |
| `w` | AddWildcard | `[..., '*']` |
| `W` | ReplaceWithWildcard | `['*']` |
| `p` | AddPlus | `[..., '+']` |
| `E` | ReplaceWithEmpty | `[]` (the server returns every attribute) |
| `r` | Range | `['sAMAccountName;range=0-*', 'memberOf;range=0-*', 'description;range=0-*']` |

`g`, `w`, `W`, `p` and `E` make the server return more attributes than requested. With `r`, the completed `;range=` options are removed from the responses again, so results keep their plain attribute names.

## Attribute Entries Chain Codes

Applied to the attribute names of add and modify operations when they are enabled with `--obfuscate-ops`. Values are never changed.

| Code | Middleware |
|------|------------|
| `C` | Case |
| `O` | OIDAttribute |
| `R` | ReorderList |

## Middleware Options

Options use upstream's keys and defaults and are set with `--obfuscate-option KEY=VALUE`. The full reference for each option is in the [ldapx README](https://github.com/Macmod/ldapx#middleware-options).

<details>
<summary>All options and their defaults</summary>

| Option | Default |
|--------|---------|
| `FiltCaseProb` | `0.7` |
| `FiltHexValueProb` | `0.7` |
| `FiltSpacingMaxSpaces` | `4` |
| `FiltPrependZerosMaxElems` | `4` |
| `FiltAddBoolMaxDepth` / `FiltAddBoolProb` | `4` / `1` |
| `FiltDblNegBoolMaxDepth` / `FiltDblNegBoolProb` | `1` / `1` |
| `FiltGarbageMaxElems` / `FiltGarbageMaxSize` | `4` / `6` |
| `FiltGarbageCharset` | `abcdefghijklmnopqrsutwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789` |
| `FiltSubstringSplitProb` | `0.7` |
| `FiltANRSubstringMaxElems` | `4` |
| `FiltTimestampGarbageMaxChars` / `FiltTimestampGarbageUseComma` | `6` / `false` |
| `FiltEqExtensibleAppendDN` | `false` |
| `FiltBitwiseDecompositionMaxBits` | `32` |
| `FiltOIDAttributeMaxSpaces` / `FiltOIDAttributeMaxZeros` / `FiltOIDAttributeIncludePrefix` | `4` / `4` / `true` |
| `FiltDNAttrNoiseProb` | `0.8` |
| `FiltObjCategoryRootDN` | none (required by `F`) |
| `FiltIgnorableUnicodeProb` / `FiltIgnorableUnicodeMode` | `0.3` / `invisible,marks` |
| `FiltAltSpaceProb` / `FiltAltSpaceIncludeVisible` | `1` / `false` |
| `FiltSortKeyFoldProb` / `FiltSortKeyFoldClasses` | `0.5` / `all` |
| `BDNCaseProb` | `0.7` |
| `BDNHexValueProb` | `0.7` |
| `BDNSpacingMaxElems` | `4` |
| `BDNOIDAttributeMaxSpaces` / `BDNOIDAttributeMaxZeros` / `BDNOIDAttributeIncludePrefix` | `4` / `4` / `true` |
| `BDNGuid` / `BDNSid` / `BDNMatch` | none (required by `U` / `I`, `BDNMatch` limits them to one base) |
| `BDNIgnorableUnicodeProb` / `BDNIgnorableUnicodeMode` | `0.3` / `invisible,marks` |
| `BDNAltSpaceProb` / `BDNAltSpaceIncludeVisible` | `1` / `false` |
| `BDNSortKeyFoldProb` / `BDNSortKeyFoldClasses` | `0.5` / `all` |
| `AttrsCaseProb` | `0.7` |
| `AttrsDuplicateProb` | `0.7` |
| `AttrsGarbageExistingMaxElems` | `4` |
| `AttrsGarbageNonExistingMaxElems` / `AttrsGarbageNonExistingMaxSize` | `4` / `6` |
| `AttrsGarbageCharset` | `abcdefghijklmnopqrsutwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789` |
| `AttrsOIDAttributeMaxSpaces` / `AttrsOIDAttributeMaxZeros` / `AttrsOIDAttributeIncludePrefix` | `4` / `4` / `true` |
| `AttrsRangeOption` | `0-*` |
| `AttrEntriesCaseProb` | `0.7` |
| `AttrEntriesOIDAttributeMaxSpaces` / `AttrEntriesOIDAttributeMaxZeros` / `AttrEntriesOIDAttributeIncludePrefix` | `4` / `4` / `true` |

</details>

## Recommended Chains

| Scenario | Flags |
|----------|-------|
| Light | `--obfuscate C --obfuscate-basedn C --obfuscate-attrlist C` |
| Default | `--obfuscate` |
| Heavy | `--obfuscate OZGSt --obfuscate-basedn CXS --obfuscate-attrlist OCGD` |

## Inspecting Obfuscated Queries

Use `-d` and `--no-cache` to log every request before and after obfuscation:

```bash
powerview domain.local/user:pass@dc --obfuscate --no-cache -d
PV > Get-DomainUser -Identity Administrator -Properties sAMAccountName,objectSid
```

```
[ldapx] Intercepted Search base='DC=wonka,DC=lab' filter=(&(samAccountType=805306368)(|(sAMAccountName=Administrator)(name=Administrator)(cn=Administrator))) attributes=['objectSid', 'sAMAccountName']
[ldapx] Changed Search base='DC=\77\6f\6e\6b\41,DC=l\61b' filter=(&(|(!(!(cn=AdmiNiSTRAtoR)))(!(!(aNR==AdMiNiStrator)))(!(!(aNR==AdMINISTrAtor))))(!(!(samAccountTypE=0805306368)))) attributes=['OBjeCtSID', 'saMacCouNtNaMe']
```

## Important Notes

- Most codes return exactly the same objects. `N`, `L` and `s` can return more: ANR matches several naming attributes, `L` follows nested membership, and a substring split is less specific than an equality.

- Upstream's `C` also changes the case of the `Z` that ends a GeneralizedTime value, and AD then matches nothing. With the default chain, `whenCreated` and `whenChanged` filters fail intermittently. Use a chain without `C` (for example `--obfuscate ZNDR`) or lower `FiltCaseProb` for those queries.

- Strict LDAP servers or intermediary tooling may reject heavily obfuscated requests. If a query fails or returns nothing, retry with a lighter chain.

- With `--use-adws`, only searches are obfuscated.

- Paged searches reuse the first page's obfuscated request for the following pages, so the server's paging cookie stays valid.

## Differences from Upstream

The port matches upstream output bit for bit, except where upstream would corrupt data or fail:

- Values that are not valid UTF-8 (binary GUIDs, SIDs) are kept byte for byte. Upstream replaces those bytes with `U+FFFD` in `C`, `s`, `I`, `E`, `U`, `W` and `K`.
- Add and modify attributes without values are left untouched, and an empty RDN value does not crash the BaseDN `X` middleware.
- Paged-search tracking keeps the last 1024 searches per connection.
- Operations ldap3 re-sends while chasing a referral carry the same obfuscation. The referral connection's own bind and server-info reads happen before it can be hooked.

Parity is verified by 2,800+ seeded test cases recorded from upstream and by a live A/B benchmark against the ldapx proxy; see `tools/ldapx` in the repository.

## Credits

- [ldapx](https://github.com/Macmod/ldapx) by Artur Marzano ([@MacmodSec](https://x.com/MacmodSec)): the middlewares ported by PowerView
- [MaLDAPtive](https://www.youtube.com/watch?v=mKRS5Iyy7Qo): DEF CON 32 talk on LDAP obfuscation and de-obfuscation by Sabajete Elezaj ([@sabi_elezi](https://x.com/sabi_elezi)) and Daniel Bohannon ([@danielhbohannon](https://x.com/danielhbohannon))
