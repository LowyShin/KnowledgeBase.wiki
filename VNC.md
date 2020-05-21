* Remote Desktop
  * RealVNC(https://www.realvnc.com/)
  * UltraVNC(https://www.uvnc.com/)
* Remote Application Window
  * XMing(http://www.straightrunning.com/XmingNotes/)

## Tips

* Find VNC display number
  * `ps -ef |grep vnc` on vncserver
  * ` /user/bin/Xvnc :3 -auth ....` -> Display 3
* Change VNC display number
  * DISPLAY=:3
* Check display mode
  * `xrandr`
  ```sh
  Screen 0: minimum 32 x 32, current 1680 x 1050, maximum 32768 x 32768
  VNC-0 connected primary 1680x1050+0+0 0mm x 0mm
   1024x768      60.00 +
   1920x1200     60.00  
   1920x1080     60.00  
   1600x1200     60.00  
   1680x1050     60.00* 
  ```
  * output : VNC-0
  * Now display : 1680x1050 (*)
  * default : 1024x768 (+)
* Change display on Linux desktop
  * `xrandr --output VNC-0 --mode "1680x1050"`
