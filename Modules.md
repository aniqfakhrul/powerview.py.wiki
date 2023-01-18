### `Get-Domain` @ `Get-NetDomain`

```
PV > Get-Domain
PV > Get-Domain -Domain domain.local
PV > Get-Domain -Domain domain.local -Count
PV > Get-Domain -Properties dc,name
PV > Get-Domain -Select wellKnownObjects
PV > Get-Domain -Select 1
PV > Get-Domain -Select dc -Where 'dc contains RANGE'
PV > Get-Domain -Select dc -Where 'dc not RANGE'
```

### `Get-Domain` @ ``