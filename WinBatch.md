### disable hibernate

* Using cmd with Administrator permission
```sh
powercfg.exe /hibernate off
```

### Minimize when start batch file

* Using `start`
  * http://piyopiyocs.blog115.fc2.com/blog-entry-731.html
  * `start /MIN %test.bat %*`
* Using `CMD`
  * https://stackoverflow.com/questions/9232308/how-do-i-minimize-the-command-prompt-from-my-bat-file
  * `cmd.exe /c start /min myfile.bat ^& exit`
* Sleep
  * 60 sec sleep using powershell : `powershell sleep 60`

* Windows ホスト名から文字を抜きとるバッチ
  * https://qiita.com/gitya107/items/97b65b0df6191e72d22b

