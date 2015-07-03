Rosbridge is one of many robotic tools which are beeing developed by a group called Robot Web Tools \cite{robotwebtools}.
\par
The basis of the robotic platform ROS \cite{ros} is roscore which is able to publish individual robot's sources to various local ports. In case we want to connect to these sources, we need to know for what the individual ports are. This could be difficult due to the dynamic port allocation. From a logical point of view of the Internet and client-server topology robot behaves as a server in this connection, and it often has no allocated static global IP address. Thus the possibility of our communication is limited to a local network. The aim of rosbridge \cite{rosbridge} tools is to fix the problem of dynamic port allocation to robot's sources from roscore. Therefore Rosbridge unifies all the ports assigned by roscore, manages them and integrates them into a single port, which acts as a single point of access to the resources of the robot. This port can also be used in a local network with no-ros applications to communicate by using rosbridge protocol. \cite{rosbridgeprotocol}
\par
Rosbridge is a quality tool that can be used for communication within the local network. When communicating it uses authentication and the communication can take place via https - therefore it contains the basic elements of security.
When transferring resources from the robot, rosbridge provides many opportunities how to work with the data and it also allows you to work with a broad spectrum of data. One of these data is also video stream, that can be transmitted using rosbridge. However the transfer of the video stream is very unoptimized and slow in rosbridge.
\par
Rosbridge is based on client-server architecture, the robot serves as a server. This distribution of architecture reveals a major problem. If the communication should take place globally, robot would need to have a public IP address. This is not a big problem for one robot, but if there were more robots, a problem with the lack of public IP addresses and increasing operating costs occurs.
One another aspect is the unnecessary use of robot's resources which are considerably more expensive than the resources of the remote server. One another aspect is the view of safety, outlined in chapter \ref{sec:communication}.


\subsection{Mjpeg server}
\label{sec:mjpegserver}
Mjpeg Server \cite{mjpegserver} belongs to a group of tools that are beeing developed by group Robot Web Tools \cite{robotwebtools} like rosbridge, but because the transmission of video over rosbridge is still not optimal, the tool mjpeg server was implemented. Mjpeg server is optimized for transmitting data stream from a robot into a non-ros applications. The most commonly used data streams include video, but there is also the possibility of transmitting other sources of similar type. When transferring video stream MJPEG server allows a wide range of options to edit video "on the fly".

\par
Significant  deficiency like in rosbridge is that the application is designed only for the local communication, and thus it does not allow the global transmission of the data stream without any external intervention.

\subsection{Robot Management System}
\label{sec:rms}
RMS \cite{rms} is a tool for managing groups of robots based on the ros platform. RMS was developed by a group of Robot Web Tool. It is basically a tool that presents a graphical user interface and the background that allows you to manage robots. RMS uses the aforementioned tools and rosbridge \ref{sec:rosbridge} mjpegserver \ref{sec:mjpegserver} to communicate with the robot and to video transmission. RMS enables authentication of user and access control. It contains graphical user interface for managing content and robots, remote control of robots and other gadgets.

\subsection{Twisted framework}
Twisted \cite{twisted} is an event-driven framework written in Python and licensed as open source. It supports different types of protocols. Particular interest for us are TCP, HTTP Websocket.
Twisted framework is based on an event driven programming, which means that the user of the framework writes a brief callback function. The main reason why I chose twisted framework is that it can listen actively to a greater number of sockets and  sockets can be of various kind. The tool that makes this possible is called reactor and its principle is shown in a picture. \ref{fig:reactor}.
