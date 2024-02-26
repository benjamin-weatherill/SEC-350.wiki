# VyOS Firewall Configuration

All `set` commands are proceeded by the `configure` command, and followed by `commit` and `save`. `exit` is used once all is saved. No limit on `set` commands in between `configure` and `commit`.

### Set hostname
`set system host-name [hostname]`

### Interfaces
To view interfaces, use `show interfaces`

Set description:

`set interfaces ethernet eth[X] description [desc]`

Set IPAddresses:

`set interfaces ethernet eth[X] address [ipaddress]/[mask]`

### Gateway
`set protocols static route 0.0.0.0/0 next-hop [ipaddress]`

`set system name-server [ipaddress]`

### NAT
`set nat source rule 10 description "[desc]"`

`set nat source rule 10 outbound-interface eth[X]`

`set nat source rule 10 source address [ipaddress]/[mask]`

`set nat source rule 10 translation address masquerade`

### DNS Forwarding
`set service dns forwarding listen-address [ipaddress]`

`set service dns forwarding allow-from [networkaddress]/[mask]`

`set service dns forwarding system`


##### Adding user

`set system login user <name> full-name "<string>"`

##### Changing password

`set system login user <name> authentication plaintest-password <password>`



##### Send logs

`set system syslog host <address> facility authpriv level info`

`commit`

`save`

`exit`

##### Remove log sending
`delete system syslog host <address> facility authpriv level info`

### END