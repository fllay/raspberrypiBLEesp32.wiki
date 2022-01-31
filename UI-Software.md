There are two parts of software. One is backend software running on a embedded linux board and another one is frontend (Web application) also running on the embedded linux board. They are connected by `Rosbridge` as shown below.


![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/sw1.png?raw=true)

`roscore` is a program to manage all messages in ROS while the frontend is serve from server programs. There are two API servers running on the embedded linux board. 

```
pi@raspberrypi:~/linorobot_ws/src/tutorial/scripts $ pm2 list
┌────┬────────────────────┬──────────┬──────┬───────────┬──────────┬──────────┐
│ id │ name               │ mode     │ ↺    │ status    │ cpu      │ memory   │
├────┼────────────────────┼──────────┼──────┼───────────┼──────────┼──────────┤
│ 1  │ app3               │ fork     │ 0    │ online    │ 0%       │ 210.5mb  │
│ 0  │ index              │ fork     │ 0    │ online    │ 0%       │ 53.7mb   │
└────┴────────────────────┴──────────┴──────┴───────────┴──────────┴──────────┘
```   

`app3` is a python code to server APIs for AI and `index` is a Nodejs code to perform house keeping. 

ROS nodes for sensor interface is contains in `kidbright_tpu_nanopi` package. There are two main sensors, camera and microphone. `audio_node.py` is a node to interface with microphone and `cam_stream.py` is a node to control camera.

```
pi@raspberrypi:~/linorobot_ws/src/kidbright_tpu_nanopi/scripts $ ls -l
total 1112
-rw-r--r-- 1 pi pi      36 Apr 26  2021 array_hf.csv
-rwxr-xr-x 1 pi pi    5814 May 13  2021 audio_node.py
-rwxr-xr-x 1 pi pi    1088 May 17  2021 cam_stream.py
-rw-r--r-- 1 pi pi    5434 Apr 26  2021 foo.csv
-rwxr-xr-x 1 pi pi     635 Apr 26  2021 get_object_center.py
-rwxr-xr-x 1 pi pi    2016 Apr 26  2021 mpu9250ros.py
-rwxr-xr-x 1 pi pi    6414 May  7  2021 save_wave.py
-rw-r--r-- 1 pi pi    5075 Apr 26  2021 save_wave_3.py
-rwxr-xr-x 1 pi pi    6449 Aug  1 18:03 save_wave_action.py
-rw-r--r-- 1 pi pi       0 Apr 26  2021 sound.wav
-rw-r--r-- 1 pi pi 1000044 Apr 29  2021 test.wav
-rwxr-xr-x 1 pi pi    5403 May 13  2021 tpu_classify.py
-rwxr-xr-x 1 pi pi    7399 May 13  2021 tpu_detect.py
-rwxr-xr-x 1 pi pi    5743 May 10  2021 wakeword_classify.py
-rwxr-xr-x 1 pi pi    7225 Apr 26  2021 wakeword_classify.py.back
-rw-r--r-- 1 pi pi   44509 Apr 26  2021 wav.csv
```


We can also see from `rosnode list` for these two nodes.

```pi@raspberrypi:~/linorobot_ws/src/kidbright_tpu_nanopi/scripts $ rosnode list
/audio_stream_746_1643555002873
/cam_stream
/rosbridge_websocket
/rosout
/rosserial_lino
/save_wave_file
/server_stdio
/talker_27721_1643596630977
/web_video_server
```

Web application is in `/home/pi/kbclientNew/nectec-client` directory. 

```
pi@raspberrypi:~/kbclientNew/nectec-client $ ls -l
total 676
drwxr-xr-x    3 pi pi   4096 Jul 28  2021 Example_ObjectDetection
-rw-r--r--    1 pi pi    399 Jul 28  2021 README.md
drwxr-xr-x    4 pi pi   4096 Jul 28  2021 aoba
-rw-r--r--    1 pi pi     53 Jul 28  2021 babel.config.js
drwxr-xr-x   10 pi pi   4096 Jan 19 06:52 dist
drwxr-xr-x    3 pi pi   4096 Jul 28  2021 eru
drwxr-xr-x    3 pi pi   4096 Jul 28  2021 hifumi
drwxr-xr-x    3 pi pi   4096 Jul 28  2021 inko
drwxr-xr-x    3 pi pi   4096 Aug  1  2021 mio
drwxr-xr-x 1038 pi pi  36864 Jul 29  2021 node_modules
-rw-r--r--    1 pi pi 597552 Jul 29  2021 package-lock.json
-rw-r--r--    1 pi pi   2527 Jul 28  2021 package.json
drwxr-xr-x    3 pi pi   4096 Jul 28  2021 public
drwxr-xr-x    8 pi pi   4096 Jul 28  2021 src
-rw-r--r--    1 pi pi    152 Jul 28  2021 vue.config.js
```

and the source code is in `src`. The web app is written using Vue framework. The projects are directories in this folder `/home/pi/kbclientNew/nectec-client/dist`. For example


```
pi@raspberrypi:~/kbclientNew/nectec-client/dist $ ls -l
total 36
drwxr-xr-x 3 pi pi 4096 Aug  2 04:48 aoba
drwxr-xr-x 4 pi pi 4096 Jan 31 12:11 cake
drwxr-xr-x 2 pi pi 4096 Aug  2 04:46 img
-rw-r--r-- 1 pi pi  484 Aug  2 04:46 index.html
drwxr-xr-x 3 pi pi 4096 Jan 31 08:16 inko
drwxr-xr-x 2 pi pi 4096 Aug  2 04:46 js
drwxr-xr-x 3 pi pi 4096 Aug  2 05:04 koguma
drwxr-xr-x 3 pi pi 4096 Aug  2 04:47 shii
drwxr-xr-x 3 pi pi 4096 Aug  2 04:46 soundApp
```

It can be observed that there are few projects here. `aoba`, `cake`, `inko`, `koguma` and `shii`. 



