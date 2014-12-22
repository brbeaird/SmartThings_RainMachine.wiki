* SmartThings doesn't have a good way to call the REST services through LAN, at least there's no documentation on how to retrieve replies through SmartHub. RainMachine is purely local on your network. In order to communicate, this has to be exposed through port forwarding. Refer to [prerequisite](https://github.com/copy-ninja/SmartThings_RainMachine/wiki/Prerequisite) for more information

* SmartThings can't handle self signed SSL for now. RainMachine SSL gives you cert that won't be recognized by any other addresses other than RainMachine's own address. Therefore this is why port 80 has to be forwarded.

* Polling in each SmartThings evice types occurs around every 10 minutes. It is reported that it is not very consistent. The devices may not show the real status.

