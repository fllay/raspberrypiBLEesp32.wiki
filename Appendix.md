## MobaXterm usage
We need to download MobaXterm installer from here [https://mobaxterm.mobatek.net/download.html](https://mobaxterm.mobatek.net/download.html). We will choose Home edition

![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/Screenshot%20(2).png?raw=true)

and we will use installer edition. 

![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/Screenshot%20(3).png?raw=true)

Let unzip and install MobaXterm.

![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/Screenshot%20(4).png?raw=true)

We just follow installation steps.
![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/moba2.png?raw=true)

Once it is installed, let open MobaXterm and click new session

![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/moba3.png?raw=true)
Then click SSH

![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/moba4.png?raw=true)
and enter the following information to get ssh connection to AI bot

![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/moba1.png?raw=true)
SSH will ask you to enter password. The password for Nanopi is "pi" and for Raspberry Pi is "raspberry". Note that when you type the password, it will not show but it is actually there. After the password is entered, we can just press Enter key.

![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/Screenshot%20(16).png?raw=true)
Once you get in, you will see the following pages.

![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/Screenshot%20(17).png?raw=true)

## MobaXterm interface
We can create, edit and delete file from the MobaXterm interface. 
![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/moba7.png?raw=true)

## Edit existing file in AI Bot
On the left of MobaXterm, you can see file and folder listing and on the right, you can see the command terminal.

![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/moba5.png?raw=true)
We can select any file on left panel to edit. For example, if we want to edit `test.py`, we just right click on file name and choose `open with default editor`

![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/moba6.png?raw=true)
Then the editor will show up and we can edit the file.

![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/Screenshot%20(28).png?raw=true)

## Create a new file
We can create a new file in current directory by clicking `New file`.
![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/moba8.png?raw=true)
We then enter a file name and click OK.
![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/moba9.png?raw=true)
Our newly created file will show up on the file panel.
![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/Screenshot%20(34).png?raw=true)

## Startup using pm2
```
pi@KidBrightAI02:~$ pm2 start /home/pi/kbclientNew/nectec-client/dist/fa/test1.py  --name test1 --interpreter python3
[PM2] Starting /home/pi/kbclientNew/nectec-client/dist/fa/test1.py in fork_mode (1 instance)
[PM2] Done.
┌─────┬──────────┬─────────────┬─────────┬─────────┬──────────┬────────┬──────┬───────────┬──────────┬──────────┬──────────┬──────────┐
│ id  │ name     │ namespace   │ version │ mode    │ pid      │ uptime │ ↺    │ status    │ cpu      │ mem      │ user     │ watching │
├─────┼──────────┼─────────────┼─────────┼─────────┼──────────┼────────┼──────┼───────────┼──────────┼──────────┼──────────┼──────────┤
│ 1   │ app3     │ default     │ 1.0.0   │ fork    │ 1071     │ 29m    │ 0    │ online    │ 0%       │ 367.3mb  │ pi       │ disabled │
│ 0   │ index    │ default     │ 1.0.0   │ fork    │ 1064     │ 29m    │ 0    │ online    │ 0%       │ 60.5mb   │ pi       │ disabled │
│ 2   │ test1    │ default     │ 0.1.0   │ fork    │ 3460     │ 0s     │ 0    │ online    │ 100%     │ 7.8mb    │ pi       │ disabled │
└─────┴──────────┴─────────────┴─────────┴─────────┴──────────┴────────┴──────┴───────────┴──────────┴──────────┴──────────┴──────────┘
[PM2][WARN] Current process list running is not in sync with saved list. Type 'pm2 save' to synchronize or enable autosync via 'pm2 set pm2:autodump true'
pi@KidBrightAI02:~$ 
pi@KidBrightAI02:~$ 
pi@KidBrightAI02:~$ 
pi@KidBrightAI02:~$ 
pi@KidBrightAI02:~$ 
pi@KidBrightAI02:~$ pm2 save
[PM2] Saving current process list...
[PM2] Successfully saved in /home/pi/.pm2/dump.pm2
pi@KidBrightAI02:~$ 
pi@KidBrightAI02:~$ 
pi@KidBrightAI02:~$ 
pi@KidBrightAI02:~$ pm2 startup
[PM2] Init System found: systemd
pi
[PM2] To setup the Startup Script, copy/paste the following command:
sudo env PATH=$PATH:/usr/bin /usr/lib/node_modules/pm2/bin/pm2 startup systemd -u pi --hp /home/pi
pi@KidBrightAI02:~$ sudo env PATH=$PATH:/usr/bin /usr/lib/node_modules/pm2/bin/pm2 startup systemd -u pi --hp /home/pi


```