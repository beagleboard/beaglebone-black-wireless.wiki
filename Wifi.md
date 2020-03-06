<pre>
$ <b>sudo connmanctl</b>
[sudo] password for debian: <b>temppwd</b>      <i color="blue">Unless you updated it, as you should.</i>
connmanctl> <b>tether wifi off</b>              <i color="blue">In case you have an old image with it enabled. Make sure you aren't connected over the tether.</i>
Error disabling wifi tethering: Already disabled
connmanctl> <b>enable wifi</b>                  <i color="blue">Probably not needed, but to be sure.</i>
Error wifi: Already enabled
connmanctl> <b>scan wifi</b>                    <i color="blue">Probably not needed, but to be sure.</i>
Scan completed for wifi
connmanctl> <b>services</b>                     <i color="blue">List off visible wifi networks.</i>
    Aloft_Guest          wifi_506583e2cd76_416c6f66745f4775657374_managed_psk
    RockIsland           wifi_506583e2cd76_526f636b49736c616e64_managed_none
connmanctl> <b>agent on</b>                     <i color="blue">To handle secure wifi networks.</i>
Agent registered
connmanctl> <b>connect <i>wifi_506583e2cd76_416c6f66745f4775657374_managed_psk</i></b>
                                         <i color="blue">Replace with your wifi network.</i>
<i>...Provide password...</i>
connmanctl> <b>quit</b>
$ 
</pre>

Good references:
* https://dougreese.com/beaglebone-black-wireless-initial-setup-and-wifi-connect.html
* https://gist.github.com/kylemanna/6930087

Datasheet for wifi chipset:
* http://www.ti.com/product/WL1835MOD