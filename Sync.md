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

* sync using pem key file
```sh
rsync -auz -e "ssh -i /home/giip/.ssh/synckey.pem" giip@giipsvr01:/home/giip/LSvr/giipsvr01/queue /home/giip/LSvr/giipsvr01 
```
* sync and remove when original file is removed
```sh
rsync -auz --delete -e "ssh -i /home/giip/.ssh/synckey.pem" giip@giipsvr01:/home/giip/LSvr/giipsvr01/queue /home/giip/LSvr/giipsvr01 
```
* sync both side
```sh
rsync -auz --delete -e "ssh -i /home/giip/.ssh/synckey.pem" giip@giipsvr01:/home/giip/LSvr/giipsvr01/queue /home/giip/LSvr/giipsvr01 
rsync -auz --delete -e "ssh -i /home/giip/.ssh/synckey.pem" /home/giip/LSvr/giipsvr01 giip@giipsvr01:/home/giip/LSvr/giipsvr01/queue
```
* sync after remove original file
```sh
rsync -auz --remove-source-files -e "ssh -i /home/giip/.ssh/synckey.pem" giip@giipsvr01:/home/giip/LSvr/giipsvr01/queue /home/giip/LSvr/giipsvr01 
```

### LSync

```
yum install --enablerepo=epel lsyncd
```
* Additional func of rsync
* Refferal
  * https://hacknote.jp/archives/5918/

### LFTP

* Sync through ftp protocol
  * https://en.wikipedia.org/wiki/Lftp
  * Sync lftp with github : https://talklowy-jp.blogspot.com/2020/07/lftpgithub.html

### Github or Gitlab

* You may your own sync function using git webhook
