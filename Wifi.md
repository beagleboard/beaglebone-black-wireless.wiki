<pre>
$ <i>sudo connmanctl</i>
<span style="color:blue">Unless you updated it, as you should.</span>
[sudo] password for debian: <i>temppwd</i> 
<span style="color:blue">In case you have an old image with it enabled. Make sure you aren't connected over the tether.</span>
connmanctl> <i>tether wifi off</i>
Error disabling wifi tethering: Already disabled
<span style="color:blue">Probably not needed, but to be sure.</span>
connmanctl> <i>enable wifi</i>
Error wifi: Already enabled
<span style="color:blue">Probably not needed, but to be sure.</span>
connmanctl> <i>scan wifi</i> 
Scan completed for wifi
<span style="color:blue">List off visible wifi networks.</span>
connmanctl> <i>services</i>
    Aloft_Guest          wifi_506583e2cd76_416c6f66745f4775657374_managed_psk
    RockIsland           wifi_506583e2cd76_526f636b49736c616e64_managed_none
<span style="color:blue">To handle secure wifi networks.</span>
connmanctl> <i>agent on</i> 
Agent registered
<span style="color:blue">Replace with your wifi network.</span>
connmanctl> <i>connect <b>wifi_506583e2cd76_416c6f66745f4775657374_managed_psk</b></i>
...Provide password...
connmanctl> <i>quit</i>
$ 
</pre>

Good references:
* https://dougreese.com/beaglebone-black-wireless-initial-setup-and-wifi-connect.html
* https://gist.github.com/kylemanna/6930087