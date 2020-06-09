## OS Version

```
cat /etc/redhat-release 
cat /etc/issue
```

## Trouble shooting

* Cannot connect internet
  * `ping <gateway IP>`
    * if not returned, check `vi /etc/sysconfig/network-scripts/ifcfg-eth0`
  * `cat /etc/resolv.conf`
    * check DNS configuration. If is not set, put `nameserver 8.8.8.8` (Google DNS)
    * if change resolve.conf, execute `systemctl restart systemd-hostnamed`
