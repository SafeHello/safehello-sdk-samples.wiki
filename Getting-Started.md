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
![SafeHello API Auth ](https://user-images.githubusercontent.com/114692/176267362-45072159-7387-46ae-a873-c9400b449220.png)
