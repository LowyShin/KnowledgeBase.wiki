## Trouble shooting

* Cannot connect internet
  * `ping <gateway IP>`
  * `cat /etc/resolv.conf`
    * check DNS configuration. If is not set, put `nameserver 8.8.8.8` (Google DNS)
