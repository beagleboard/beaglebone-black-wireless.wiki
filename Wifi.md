```sh
$ _sudo connmanctl_
[sudo] password for debian: _temppwd_ # Unless you updated it, as you should.
connmanctl> _tether wifi off_ # In case you have an old image with it enabled. Make sure you aren't connected over the tether.
Error disabling wifi tethering: Already disabled
connmanctl> _enable wifi_ # Probably not needed, but to be sure.
Error wifi: Already enabled
connmanctl> _scan wifi_ # Probably not needed, but to be sure.
Scan completed for wifi
connmanctl> _services_ # To list off visible wifi networks.
    Aloft_Guest          wifi_506583e2cd76_416c6f66745f4775657374_managed_psk
    RockIsland           wifi_506583e2cd76_526f636b49736c616e64_managed_none
connmanctl> _agent on_ # To handle secure wifi networks.
Agent registered
connmanctl> _connect_ _**wifi_506583e2cd76_416c6f66745f4775657374_managed_psk**_ # Replace with your wifi network.
...Provide password...
connmanctl> _quit_
$ 
```

Good references:
* https://dougreese.com/beaglebone-black-wireless-initial-setup-and-wifi-connect.html
* https://gist.github.com/kylemanna/6930087