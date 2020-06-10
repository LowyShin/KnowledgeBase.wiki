### Resilio Sync

* https://www.resilio.com/individuals/
  * free for individual
* Simple web UI
* Using tcp single port
* Multi machine sync
* sync by chunk

### Rsync

```sh
yum -y install libxml2-devel lua-devel lua-static lsyncd xinetd rdiff-backup rsync openssl
```
* Simple install, easy to use cli
* Using SSH port
* easy to cron using rsa(no password by private key)
  * https://qiita.com/hirohiro77/items/2e2e9efb25486d8a9870

### LSync

```
yum install --enablerepo=epel lsyncd
```
* Additional func of rsync
* Refferal
  * https://hacknote.jp/archives/5918/

### Github or Gitlab

* You may your own sync function using git webhook
