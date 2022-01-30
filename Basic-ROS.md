Robot Operating System (ROS) is a communication system to exchange message among programs. It is similar to Line application where people can exchange messages. Each person in Line application is a running program which can either wait or send message to other persons. In ROS terminology, each running program is called node. We can think of each node as a person in Line app. 

![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/ros1.png?raw=true)

There are three type of communications in ROS.
* Pub/Sub
* Service
* Action

Pub/Sub is the fastest way to exchange messages among nodes. A message can be sent from a node to a node (1:1), a node to many nodes (1:N) or many nodes to many nodes (N:N). 

![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/ros2.png?raw=true)

Service is similar to ask a question and wait for an answer. An example below shows that the client ask for time from the server and the client is waiting for the answer from the server.
![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/ros3.png?raw=true)


![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/ros4.png?raw=true)
![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/ros5.png?raw=true)
![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/ros6.png?raw=true)
![](https://github.com/fllay/raspberrypiBLEesp32/blob/main/images/ros7.png?raw=true)