
The SafeHello services have been architected for high availability, low latency, and scalability. The SDK consists of lightweight libraries to be installed in your client applications, iOS and Android. There is a server package available for NodeJS. Finally, a set of APIS that are utilized by both the client and server applications.  The initial handshake from the server to APIs is executed over an https endpoint using json as the serialization method.  Once that handshake is complete, your server application retrieves ephemeral tokens to be used by your mobile applications.  These tokens are created per user in your application.  Once those tokens are created and transferred to your mobile client. The mobile application can initialize the sdk library. These tokens are utilized to authenticate against the safehellow Client Broker, via a websocket connection. All the peer to peer communication is executed over the websocket connections utilizing a json message protocol. See figure 1, for a graphical representation of the logical components.

<img width="1040" alt="SDK-Overview" src="https://user-images.githubusercontent.com/114692/176266072-f8237cf3-8f40-45e0-b24a-5c58e3573b0b.png">

Figure 1


```mermaid
  graph TD;
      A-->B;
      A-->C;
      B-->D;
      C-->D;
```