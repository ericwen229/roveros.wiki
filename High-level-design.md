RoverOS is a bridge between ROS system and non-ROS system. It is a WebSocket server that translates requests (from client to server) to ROS messages, and also translates ROS messages to requests (from server to client). Compared with other bridging utilities like ROSBridge which simply redirect ROS messages to clients (in a different format though), it aims to provide a simpler interface with additional functions (like image encoding).

RoverOS is also a library that allows programmers to write their own applications involving ROS with a set of easy-to-use API. Create a handler anywhere in the program to publish/subscribe messages, and no need to care about creating/destroying nodes at all (they've already been taken care of).

The conceptual model of RoverOS consists of three layers:

1. WebSocket interface
2. Intermediate functionalities
3. ROS node & topic management

The first layer handles interactions with clients. The second layer include stuff like image encoding, which acts as a bridge between client interactions and ROS functionalities. The third layer manages ROS nodes and topics, and provides a set of easy-to-use APIs to the other two layers.