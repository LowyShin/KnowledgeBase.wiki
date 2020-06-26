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
