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

We just included **spring-boot-starter-web and spring-boot-starter-websocket** into the project and that’s pretty enough to be able to receive messages from outside.

2)Next step is to configure WebSockets. Create class **WebSocketConfiguration** where we will put all settings we need to start with sockets.

`@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfiguration extends AbstractWebSocketMessageBrokerConfigurer{
    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/socket")
                .setAllowedOrigins("*")
                .withSockJS();
    }

    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.setApplicationDestinationPrefixes("/app")
                .enableSimpleBroker("/chat");
    }
}`

Here we define the endpoint, that our clients will use to connect to the server. So, the URL for connection will be http://localhost:8080/socket/.

We allow the server to receive requests from any origin. For that we will use not “clean” websockets, but with **SockJS**.

`@Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.setApplicationDestinationPrefixes("/app")
                .enableSimpleBroker("/chat");
    }`

when our client will send message through socket, the URL to send will look approximately like this: http://localhost:8080/app/…/…

Important: For now we will have just one subscription — /chat. So clients will subscribe to this subscription and will wait from messages from the server.

4) We need to add before starting using WebSockets — is the controller.

The same as** @RequestMapping **for RestController we need to use** @MessageMapping** for websockets.
So, here we set up **@MessageMapping(“/send/message”)**, and once this URL will be triggered, we will simply send message to all clients subscribed to **/chat subscription**.

Thats it for backend.

For Front-end i.e in our Angular Application, we need to install some dependencies.

1) Inside the project we have to install tree libraries with commands:

**npm install stompjs;**
**npm install sockjs-client**
**npm install jquery** (just to quickly access the DOM elements)

2) **app.component.ts**
 `import { Component } from '@angular/core';
import * as Stomp from 'stompjs';
import * as SockJS from 'sockjs-client';
import $ from 'jquery';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  private serverUrl = 'http://localhost:8080/socket'
  private title = 'WebSockets chat';
  private stompClient;

  constructor(){
    this.initializeWebSocketConnection();
  }

  initializeWebSocketConnection(){
    let ws = new SockJS(this.serverUrl);
    this.stompClient = Stomp.over(ws);
    let that = this;
    this.stompClient.connect({}, function(frame) {
      that.stompClient.subscribe("/chat", (message) => {
        if(message.body) {
          $(".chat").append("<div class='message'>"+message.body+"</div>")
          console.log(message.body);
        }
      });
    });
  }

  sendMessage(message){
    this.stompClient.send("/app/send/message" , {}, message);
    $('#input').val('');
  }

}`

3) So, in the initializeWebSocketConnection() method we define let ws = new SockJS(this.serverUrl). And our serverUrl is http://localhost:8080/socket. So, this is the endpoint that we added in the registerStompEndpoints() method in the server code.
After that we told our stompClient to subscribe to the “/chat” channel, that is defined in the WebSocketConfiguration class in Java application.

4)