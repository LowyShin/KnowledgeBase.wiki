
* Check word contains the file

```shell
strTxt=`cat ../gitrst.txt`
if [[ $strTxt == *"file changed"* ]]; then
  echo "File changed!!!"
fi
```