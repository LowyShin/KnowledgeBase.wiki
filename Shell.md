
* Fileに特定文字が含まれているのかを判断

```shell
strTxt=`cat ../gitrst.txt`
if [[ $strTxt == *"file changed"* ]]; then
  echo "File changed!!!"
fi
```