### Steps to integrate
1. Get an API key from the developer portal. https://sdk.prod.safehello.com/
1. Install the safehello npm package in your node application. Add code to configure your api token.
1. Create an endpoint in your server application to create an event, add users, and generate the ephemeral tokens for your mobile clients. Sample code in Sample/NodeJS
1. Install the safehello sdsk package into your mobile application. 
1. Call your server endpoint to retrieve the event ID, and ephemeral token.
1. Wire up the XXXX class to initialize with the event id and ephemeral token.



### Generate Ephermeral client token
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

***
### Next Steps
[[Use Cases]]