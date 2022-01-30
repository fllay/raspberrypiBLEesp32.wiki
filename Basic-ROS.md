Robot Operating System (ROS) is a communication system to exchange message among programs. It is similar to Line application where people can exchange messages. Each person in Line application is a running program which can either wait or send message to other persons. In ROS terminology, each running program is called node. We can think of each node as a person in Line app. 

![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/ros1.png?raw=true)

There are three type of communications in ROS.
* Pub/Sub
* Service
* Action

ROS Pub/Sub is the fastest way to exchange messages among nodes. A message can be sent from a node to a node (1:1), a node to many nodes (1:N) or many nodes to many nodes (N:N). 

![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/ros2.png?raw=true)

ROS service is similar to ask a question and wait for an answer. An example below shows that the client ask for time from the server and the client is waiting for the answer from the server. It can be used for short processing time task. 

![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/ros3.png?raw=true)

For long processing time task, we can use ROS action. The difference between action and service is that ROS action will return progress during waiting time and, hence, the client will know the task progress. The example of ROS action is robot navigation. Since, the robot will take sometime to move from point A to point B, it has to report progress so that the client will know the robot status such as running, finding route or reaching destination.


![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/ros4.png?raw=true)

The following table is ROS command lines to interact with ROS. The star rating indicates that the importance of the commands.

![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/ros5.png?raw=true)
![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/ros6.png?raw=true)
![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/ros7.png?raw=true)

`rosnode list` is a command to list all running ROS node.

```
pi@raspberrypi:~/kbclientNew/nectec-client/dist/cake $ rosnode list
/audio_stream_761_1642600357700
/cam_stream
/rosbridge_websocket
/rosout
/rosserial_lino
/save_wave_file
/server_stdio
/web_video_server
```

and `rostopic list` is a command to show all topics.

```
pi@raspberrypi:~/kbclientNew/nectec-client/dist/cake $ rostopic list
/a1
/audio_int
/client_count
/cmd_vel
/connected_clients
/diagnostics
/inference
/inputAN
/output
/output/image_raw/compressed
/record_status
/rosout
/rosout_agg
/save_wave_file/cancel
/save_wave_file/feedback
/save_wave_file/goal
/save_wave_file/result
/save_wave_file/status
/sound_level
/std_done
/std_out
/std_out_python
/voltage
```


