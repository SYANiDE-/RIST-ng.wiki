### Setting SYSTEM environment variables on Windows 10  (and not far off for previous versions)
In start menu,   type "Environment Variables".   You want the one for SYSTEM ENVARS:
![https://i.imgur.com/CtAy5FC.png](https://i.imgur.com/CtAy5FC.png)

Select "Environment Variables" button:
![https://i.imgur.com/gXf3VGV.png](https://i.imgur.com/gXf3VGV.png)

Select PATH envar and click edit:
![https://i.imgur.com/CkpArTG.png](https://i.imgur.com/CkpArTG.png)

You should use the new and edit buttons to put your Python36 install directory and scripts folder on the path.   Try to follow such that you've duplicated the following screenie, for the two highlghted entries.
![https://i.imgur.com/4PcRCw3.png](https://i.imgur.com/4PcRCw3.png)

After this has been performed, you should be able to call python from anywhere on the command line, so the following should work:
`"python --version"`