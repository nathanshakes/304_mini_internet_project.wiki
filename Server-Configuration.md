# Server Configuration
The Mini-Internet should be run on an Ubuntu server or VM. This version of the Mini-Internet has been tested on Ubuntu Server 24.04.

Firstly ensure that you edit `/etc/sudo.conf` and add the following line:
```
/etc/sudo.conf
--------------
Set probe_interfaces false
```

This stops the system from probing every interface which will drastically slow down the server because of all of the virtual interfaces added by the Mini-Internet.

Ensure that the server has been updated as restarting the Mini-Internet during teaching periods is not straightforward and should be avoided where possible.

The start_304 script included in this git will check for the required packages needed to run the Mini-Internet and will install them if they are not found.