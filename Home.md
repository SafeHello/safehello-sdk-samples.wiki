# Software Development Kit (SDK) Overview
The Safehello sdk enables you to add SafeHello functionality to your application and/or platform. The sdk allows you to pick and choose features to enable the end user experience that makes sense for your application. The SDK consists of server side APIs, and client libraries for both iOS and Android mobile devices. Integrating the functionality into your application is quick and easy. Our components are available in most package managers for iOS, Android, and NodeJS.


### Table Of Contents
1. [Features](#features)
2. [Architecture](#Architecture)
3. [Samples](#Samples)
4. [Getting Started](#Getting-Started)
5. [Use Cases](#Use-Cases)
6. [References](#References) 
7. [Glossary](#glossary)

#### Features

* SafeSignal - SafeSignal is used for both parties in a meet to display a color and unique code signal between both devices. It is used to identify each party member when meeting.

* SafeSketch - SafeSketch is a screen that allows both parties to draw a series of marks on their touch screen.  When both are done, they can confirm to make sure the person they are talking to is the person that was connected with online.

* SafeWatch - SafeWatch allows each party in an event to share their location with a trusted 3rd party via a web page, so no need for the 3rd party to install an app on their device.

* SafeShare - SafeShare allows each party in an event to share information with the other parties. This can included location data, structured and unstructured data. i.e. selfie or payment information.
***

#### Architecture
 
The SafeHello services have been architected for high availability, low latency, and scalability. The SDK consists of lightweight libraries to be installed in your client applications, iOS and Android. There is a server package available for NodeJS. Finally, a set of APIS that are utilized by both the client and server applications. The services are a set of rest and web-socket endpoints that work with the mobile libraries to deliver a cohesive end user workflow. Our datastores are highly scalable and geo-redundant to deliver a reliable service that you can count on in your application.
<img width="1040" alt="SDK-Overview" src="https://user-images.githubusercontent.com/114692/176266072-f8237cf3-8f40-45e0-b24a-5c58e3573b0b.png">
_Figure 1_

The diagram in figure 1, shows a typical system architecture for a mobile app that has a cloud backend and communicates with the SafeHello services.  The black boxes in the server and mobile clients represent the respective libraries/packages that contain the SafeHello SDK libraries to embed functionality into your application.

### Authentication
The initial handshake from the server to APIs is executed over an https endpoint using json as the serialization method.  Once that handshake is complete, your server application retrieves ephemeral tokens to be used by your mobile applications.  These tokens are created per user in your application.  Once those tokens are created and transferred to your mobile client. The mobile application can initialize the sdk library. These tokens are utilized to authenticate against the safehello Client Broker, via a websocket connection. All the peer to peer communication is executed over the websocket connections utilizing a json message protocol. See figure 1, for a graphical representation of the logical components.


***

#### Samples

Samples for each platform are located in this repository. Each in a subdirectory under the samples folder.

[[Server Walk through|3.0 server-walk-through]]

[[iOS Walk through|3.1. ios-walkthrough]]

[iOS mobile with swift server sample](https://github.com/HopCommunity/safehello-ios-sdk-samples/tree/main/iOS)

[[Android Walk through|3.2. android-walkthrough]]

[[Web Walk through|3.3-Web-walk-through]]


***

#### Getting Started
### Steps to integrate
1. Get an API key from [API Support](https://github.com/SafeHello/safehello-sdk-samples/wiki#api-token)
1. Install the safehello npm package in your node application. Add code to configure your api token.
1. Create an endpoint in your server application to create an event, add users, and generate the ephemeral tokens for your mobile clients. Sample code in Sample/NodeJS
1. Install the safehello sdsk package into your mobile application. 
1. Call your server endpoint to retrieve the event ID, and ephemeral token.
1. Wire up the XXXX class to initialize with the event id and ephemeral token.



### Generate Ephemeral client token
How to Authenticate your mobile clients.
The server api utilizes a key that you want to keep secret, this is used to authenticate with our APIs.  An ephemeral key is generated for each  mobile device so that they can authenticate with our client side APIs. 

<!--
`sequenceDiagram`
`title SafeHello Mobile Token Creation`
`Mobile App->>Server App:Token Request`
`Server App->>SafeHello Rest API:Authenticate`
`SafeHello Rest API->>Server App:Tokens`
`Server App->>Mobile App: Token Response`
`Mobile App->>SafeHello Mobile Stream:connect`
`SafeHello Mobile Stream->>Mobile App :Event Streaming Starts`
-->
![SafeHello API Auth ](https://mermaid.ink/img/pako:eNptkUFOAzEMRa8SeV0ukEWlEVSCBRLqsMzGJG6JOnGGxKmEqt4dj5hSOqBsHPvp-__kBD4HAguVPhqxp4eI-4LJsUQZyPS4o0cahmye81vUxms-EJv7Qigxs-O53Y3j3XrdUzlSmS72m9tOqlUcXycT9iO61aHpXp5s1-SddKdHIaX_AP-I14Xq1Yk1l-11zFxp6XKZqReNk6zPzOTl9_ob4GaHsZujGp5HkfdaYRE1NR1YQaKSMAZ92pNjYxxowEQOrJYBy8GB47NybQyaeROi5AJ2h0OlFWCT3H-yByul0QWa_2amzl9OuZ4V)


## Api Token

In order to access the safe hello sdk, you will need an API Token. This is a global token for your account which will be used to generate ephemeral user tokens.  This token should be kept secret and never used from a client side application. It should only be used in your api code.

## Generate an API Token
Please email api-support@safehello.com to attain an api token. Please include your name, title, email, phone number and company name in that request.

***
#### User Cases

- person to person meeting.

#### References

### Language Specific Libraries
* [[iOS]]
* [[Android]]
* [[NodeJS|6.3-NodeJS-npm-package]]
* [[Rest API|6.4-Rest-API-Overview]]


#### Glossary



- **API Token** 
This is a token used by your backend server to access account wide apis. This has access to all of the Rest endpoints . This token is used in all api calls to the SafeHello Rest endpoints.

- **Client Token** 
This is an ephemeral token used by a single mobile device. This token only has access to the data for the user the token was issued to.  It is used to authenticate within the mobile sdk libraries and is used to access the rest and websocket endpoints in the SafeHello APIs.

- **Sample Server** 
This is an example of the server to server calls for the SafeHello sdk that would be implemented by your applications backend. The primary function of this server is to access the capabilities to create client tokens, create and delete events in the SafeHello apis.

- **Event**
An event is the object that represents two more more people meeting in real life to complete a transaction.  This is the main concept expressed in the SafeHello sdk. Examples of Events would be a rideshare picking up a passenger, a contractor visiting a customer at their residence, two people meeting for a date. The examples are endless. They represent the in real life portion of your application.





