The SafeHello services have been architected for high availability, low latency, and scalability. The SDK consists of lightweight libraries to be installed in your client applications, iOS and Android. There is a server package available for NodeJS. Finally, a set of APIS that are utilized by both the client and server applications. The services are a set of rest and web-socket endpoints that work with the mobile libraries to deliver a cohesive end user workflow. Our datastores are highly scalable and geo-redundant to deliver a reliable service that you can count on in your application.
<img width="1040" alt="SDK-Overview" src="https://user-images.githubusercontent.com/114692/176266072-f8237cf3-8f40-45e0-b24a-5c58e3573b0b.png">
_Figure 1_

The diagram in figure 1, shows a typical system architecture for a mobile app that has a cloud backend and communicates with the SafeHello services.  The black boxes in the server and mobile clients represent the respective libraries/packages that contain the SafeHello SDK libraries to embed functionality into your application.

### Authentication
The initial handshake from the server to APIs is executed over an https endpoint using json as the serialization method.  Once that handshake is complete, your server application retrieves ephemeral tokens to be used by your mobile applications.  These tokens are created per user in your application.  Once those tokens are created and transferred to your mobile client. The mobile application can initialize the sdk library. These tokens are utilized to authenticate against the safehello Client Broker, via a websocket connection. All the peer to peer communication is executed over the websocket connections utilizing a json message protocol. See figure 1, for a graphical representation of the logical components.


***

### Next Steps
[[Samples]]

