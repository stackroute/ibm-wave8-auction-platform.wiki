WebSocket is a communications protocol for a persistent, bi-directional, full-duplex TCP connection from a user’s web browser to a server. 
A WebSocket connection is initiated by sending a WebSocket handshake request from a browser’s HTTP connection to a server to upgrade the connection. Along with the upgrade request header, the handshake request includes a 64-bit Sec-WebSocket-Key header. The server responds with a hash of the key in a Sec-Websocket-Auth header. This header exchange prevents a caching proxy from resending previous WebSocket exchanges.

Interfaces
1)WebSocket
The primary interface for connecting to a WebSocket server and then sending and receiving data on the connection.
2)CloseEvent
The event sent by the WebSocket object when the connection closes.
3)MessageEvent
The event sent by the WebSocket object when a message is received from the server.

Get Started with Web Socket in Spring Boot Application:

1) First of all, we will set up Java project for this. The pom.xml file will contain just two dependencies we need at the moment.

We just included **spring-boot-starter-web and spring-boot-starter-websocket **into the project and that’s pretty enough to be able to receive messages from outside.

2)Next step is to configure WebSockets. Create class **WebSocketConfiguration** where we will put all settings we need to start with sockets.

3)