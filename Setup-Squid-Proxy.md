# Setup Squid Proxy on Ubuntu

* Refer [Squid Setup for ubuntu](https://help.ubuntu.com/12.04/serverguide/squid.html) Guide for setting up the squid proxy.

## Transparent Proxy
Perform following modifications to your "/etc/squid3/squid.conf"
### modify default port of your http proxy from 3128 to 8888

```
#http_port 3128 
http_port 8888
```

### Modify config to allow all the traffic to pass through the proxy.
```
http_access allow all
#http_access allow manager localhost
#http_access deny manager
```

### Run following command for restarting squid3.
```
$ sudo service squid3 restart
```