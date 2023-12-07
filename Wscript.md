* Parameter(argument)
  * Wscript.Arguments.Item(i)
```dos
wscript giiptest.wsf svr01
```
```vbs
<job id="giiptest">
<script language="VBScript">
msgbox Wscript.Arguments.Item(0)
</script>
</job>
```

### wscript opentextfile readall 

* http://vbs.crap.jp/content/io/io1.shtml

  ```vb
    Set objFso = WScript.CreateObject("Scripting.FileSystemObject")

    '直前の処理のエラーナンバーを取得してエラーが無ければ
    If Err.Number = 0 Then
        'C:\のtest.txtを読込
        Set objFile = objFso.OpenTextFile("C:\test.txt")
            If Err.Number = 0 Then
                'ファイルの内容を全て変数に格納
                strRet = objFile.ReadAll
                '結果表示
                Wscript.Echo strRet
                'ファイルをクローズ
                objFile.Close
            Else
                'エラーの内容(Description)出力
                WScript.Echo "ファイルが開けません: " & Err.Description
            End If
    Else
        'エラーの内容(Description)出力
        WScript.Echo "エラー " & Err.Description
    End If	
  ```

* http://win-script.net/vbs-filesystemobject/readall/
  * simple. 

* http://officetanaka.net/excel/vba/filesystemobject/textstream07.htm
  * with example
  ```vb
    Set FSO = CreateObject("Scripting.FileSystemObject")
    ''C:\Work\Sample.txtの全ての文字を読み込んで表示します
    With FSO.GetFile("C:\Work\Sample.txt").OpenAsTextStream
        buf = .ReadAll
        MsgBox buf
        .Close
    End With
  ```

```vb
Private Sub Command1_Click()
Dim Fso As Variant
Dim FsoStream As Variant
'create object
Set Fso = CreateObject("Scripting.FileSystemObject")
'open file
Set FsoStream = Fso.OpenTextFile(App.Path & "\yourfile.txt", ForReading, -1)
'read file
Do While Not FsoStream.AtEndOfStream
    List1.AddItem FsoStream.ReadLine
Loop
'close file
FsoStream.Close
'clean up
Set FsoStream = Nothing
Set Fso = Nothing
End Sub
```
