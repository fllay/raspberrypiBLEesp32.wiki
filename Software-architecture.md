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