# Remote robots ROBO@FIT WIKI

![uvod][uvod]

Nowadays, there are no cheap and easy robot management systems which would be able to provide fast and secure communication over a public network.
This work deals with creating a communication platform which enables secure global communication between a client and a robot and ensures management of robots. To solve the problem I have designed a communication layer based on client-server architecture allowing non-ros applications to communicate with platforms based on ROS, using a specified protocol.
When solving the problem I divided the application into three different subsections: a web client, a client for the robot and a server.
The result of this work is the presentation of a functional system that can globally manage and communicate with the selected robot. The system provides an overview of the current status of selected robots.
In already existing solutions I mentioned above the robot acts as a server in architecture, which  is not an appropriate solution in practice.
The main contribution of this work consists in exchanging roles, where robot acts as a client. Therefore it is possible to provide the robot with cheap computing power of server and thus to save valuable resources of the robot. 
One another benefit of this work is constructing a tool that allows global communication between the client and the robot and ensures the safety of this communication. It also represents the interface between non-ros applications and robots based on the ros platform. It provides advanced management of robots and clients, solves client's access rights to robots and helps to increase the efficiency of the robot.

[robotwebtools]: http://robotwebtools.org/index.html
[amazon]: https://www.youtube.com/watch?v=quWFjS3Ci7A
[twisted]: https://twistedmatrix.com/trac/
[heroku]: https://devcenter.heroku.com/articles/websocket-securityl
[clanek]: http://www.pewinternet.org/2014/08/06/future-of-jobs/
[rosbridge]: http://wiki.ros.org/rosbridge_suite
[mjpegserver]: http://wiki.ros.org/mjpeg_server
[rosbridgeprotocol]: https://github.com/xtichy09/Remote-robots-ROBOFIT/wiki/7.-Remote-robots-protocol
[robofit]: http://www.fit.vutbr.cz/research/groups/robo/
[login]: http://37.205.11.196/login.html
[rms]: http://wiki.ros.org/rms
[dokumentace]: https://github.com/xtichy09/Remote-robots-ROBOFIT
[http]: http://code.tutsplus.com/tutorials/http-headers-for-dummies--net-8039
[roslib]: http://wiki.ros.org/roslib
[ros]: http://www.ros.org/
[communication]: https://github.com/xtichy09/Remote-robots-ROBOFIT/wiki/4.-Communication-and-working

[reactor]: https://github.com/xtichy09/Img/blob/master/remote_robots_doc/reactor.png "Reactor"
[navrh]: https://github.com/xtichy09/Img/blob/master/remote_robots_doc/navrh.pdf "Img"
[podnavrh]: https://github.com/xtichy09/Img/blob/master/remote_robots_doc/podnavrh.pdf "Img"
[bezpecnost]: https://github.com/xtichy09/Img/blob/master/remote_robots_doc/bezpecnost.pdf "Security"
[uvod]: https://github.com/xtichy09/Img/blob/master/remote_robots_doc/uvod2.png "Uvod"

