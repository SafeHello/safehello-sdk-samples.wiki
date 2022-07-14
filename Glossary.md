

- **API Token** 
This is a token used by your backend server to access account wide apis. This has access to all of the Rest endpoints . This token is used in all api calls to the SafeHello Rest endpoints.

- **Client Token** 
This is an ephemeral token used by a single mobile device. This token only has access to the data for the user the token was issued to.  It is used to authenticate within the mobile sdk libraries and is used to access the rest and websocket endpoints in the SafeHello APIs.

- **Sample Server** 
This is an example of the server to server calls for the SafeHello sdk that would be implemented by your applications backend. The primary function of this server is to access the capabilities to create client tokens, create and delete events in the SafeHello apis.

-- **Event**
An event is the object that represents two more more people meeting in real life to complete a transaction.  This is the main concept expressed in the SafeHello sdk. Examples of Events would be a rideshare picking up a passenger, a contractor visiting a customer at their residence, two people meeting for a date. The examples are endless. They represent the in real life portion of your application.

