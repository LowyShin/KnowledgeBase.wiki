* Kill all process fixed name
  * `ps aux | grep <processname> | grep -v grep | awk '{ print "kill -9", $2 }' | sh`
  * https://qiita.com/masarufuruya/items/409679c1006980ef1b60

* split - separate the file
  * https://uxmilk.jp/8584
```shell
split -d -b 99M -a 3 orgfile.log split_file
```
* options
  * -d : change sub-string to number
  * -b : split each bytes
  * -a n : split number of n

* Check word contains the file

```shell
strTxt=`cat ../gitrst.txt`
if [[ $strTxt == *"file changed"* ]]; then
  echo "File changed!!!"
fi
```