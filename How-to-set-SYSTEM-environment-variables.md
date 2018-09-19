### Setting SYSTEM environment variables on Windows 10  (and not far off for previous versions)
In start menu,   type "Environment Variables".   You want the one for SYSTEM ENVARS:<br>
![https://i.imgur.com/CtAy5FC.png](https://i.imgur.com/CtAy5FC.png)
<br>
Select "Environment Variables" button:<br>
![https://i.imgur.com/gXf3VGV.png](https://i.imgur.com/gXf3VGV.png)
<br>
Select PATH envar and click edit:<br>
![https://i.imgur.com/CkpArTG.png](https://i.imgur.com/CkpArTG.png)
<br>
You should use the new and edit buttons to put your Python36 install directory and scripts folder on the path.   Try to follow such that you've duplicated the following screenie, for the two highlghted entries.<br>
![https://i.imgur.com/4PcRCw3.png](https://i.imgur.com/4PcRCw3.png)
<br>
After this has been performed, you should be able to call python from anywhere on the command line, so the following should work:<br>
`"python --version"`
<br>