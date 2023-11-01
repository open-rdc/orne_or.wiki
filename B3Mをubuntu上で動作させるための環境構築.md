```
$ cd /etc/  
$ sudo su  
$ sudo vim rc.local
``` 
rc.localに以下を記載する  
```
#!/bin/sh

## KO Driver
modprobe ftdi-sio
# Dual USB adapter
echo 165c 0009 > /sys/bus/usb-serial/drivers/ftdi_sio/new_id
```
ファイル作成後、ファイルに権限を与える  
`$ chmod u+x /etc/rc.local`  
権限を与えたら、再起動する
再起動後、`/dev`を確認し、`ttyUSB0`というデバイスファイルが生成されているのを確認する  
```
$ ls /dev | grep ttyUSB

#output
ttyUSB0
```