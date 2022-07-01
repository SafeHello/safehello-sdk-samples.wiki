# How to integrate and launch SafeHello SDK for iOS

This tutorial will show you how to integrate SafeHello SDK into your iOS Application using Swift Package Manager and SwiftUI.

## Getting Started

Go ahead and [download](https://github.com/HopCommunity/safehello-ios-sdk-samples/tree/main/iOS) the starter material, which already provided the UI and server-side component, as we’re only interested in the SafeHello integration. 

### Client Side
Let’s review the basic UI setup defined in the starter project (Go to the downloaded project, `basic-integration -> starter`, you can open the project in the `final` subfolder if you want to peek at the final result). Run the app on your device or simulator.

<p align="center">
    <kbd>
        <img src="https://user-images.githubusercontent.com/3711121/176274979-a10a0364-f74e-4b02-8783-2671d2250d31.png" width="200"/>
    </kbd>
</p>

So far is a simple UI that contains two buttons (none of them, perform any action yet).

### Server Side

The server component can be accessed in two ways:

**1. Docker**

```bash
$ docker run -d -p 80:8080 -e TOKEN='YOUR_API_KEY' safehello/getting-started-server:1.0
```

**2. Build and run from source code**

The downloaded material also contains a `server` folder, which is a simple backend implementation that communicates with SafeHello Server to generate SafeHello Tokens. To run the server, we need to install [Vapor](https://docs.vapor.codes/), and in the server folder run the following command:

```bash
$ export TOKEN='YOUR_API_KEY' & vapor build & vapor run
```

**Note:** Contact SafeHello Technical Support to receive an API Token

## Install SafeHello into your project using SPM

The first thing we need to do is to add the SafeHello SDK to our project, to do that, let’s follow the following steps:

1. In Xcode, select from the menu File > Add Packages… and enter https://github.com/HopCommunity/safehello-ios-binary-sdk.git as the package URL.

2. Select the latest version from our release page.

3. Kept the app target that should include the SafeHelloSDK product.

<p align="center">
    <kbd>
       <img src="https://user-images.githubusercontent.com/3711121/176284289-4d112042-5770-42f1-97d8-9e2948312a8f.gif">
    </kbd>
</p>

Note: For other installation instructions follow the steps described [here](https://github.com/HopCommunity/safehello-ios-binary-sdk.git).

## Import and Connect to SafeHelloSDK

Once we have integrated SafeHello into our project, the next step is to import the SDK, open the `ContentView.swift` (if it’s not open yet), and at the top of the file add the following line: 

```swift
import SafeHelloSDK
```

Above the `createNewSafeHelloSession()` method, let’s add the following helper method: 

```swift
private func connectToSafeHello(with userId: String, completion: @escaping (Error?) -> Void) {
    let url = URL(string: "http://127.0.0.1:8080/tokens/\(userId)")! // 1
    URLSession.shared.dataTask(with: url) { data, response, error in
        guard let data = data, let token = try? JSONDecoder().decode([String: String].self, from: data)["token"] else { // 2
            print(">>> An error has ocurred while fetching token")
            return completion(error)
        }

        SafeHelloClient.shared.token = token // 3
        SafeHelloClient.shared.connect { error in // 4
            if let error = error {
                print(">>> SafeHello connection failed with error: \(error)")
            } else {
                print(">>> SafeHello connected successfully!")
            }
            completion(error)
        }
    }.resume()
}
```

Let’s explain what this helper method is doing based on the comment number in the source code:

1. We create an URL that points to our backend tokens endpoint generation, for the sake of this example, we're using the localhost. In this particular implementation, we are expecting users to pass their user id as a path parameter (so, internally we link the user id with the token).

2. We decoded the data that we received from the server into a Dictionary, from which we have access to the token value using the "token" key.

3. Set the fetched token on the SafeHelloClient’s token property

4. Request a connection to the SafeHello Server

## Create and launch SafeHello Flow

Let’s add the following properties below the current eventId property defined in the view.

```swift
Struct ContentView: View {     
    ....
    @State private var config: Config?
    private static let hostUserId = "host-id"
    private static let participantId = "participant-id"
    ....
}
```

The configuration contains details about the current user's id and event that will be present and also allows us to customize the initial title and subtitle that could be specific to your app. `hostUserId` and `participantId` are hardcoded identifiers that will be used later to represent our users.

To show the SafeHello flow, we need to apply the `.showSafeHello(:_)` modifier to the inner `VStack` (the one that is inside the NavigationView), apply the modifier like this: 

```swift
NavigationView {
    VStack(spacing: 20) {
        ....         
    }
    .padding(.horizontal)
    .font(.callout.bold())
    .showSafeHello(config: $config)
}
.preferredColorScheme(.light) 
```

Now let’s update the `createNewSafeHelloSession()` method with the following code:

```swift
private func createNewSafeHelloSession() {
    connectToSafeHello(with: hostUserId) { error in // 1
        guard error == nil else { return }
        SafeHelloClient.shared.createMeeting(senderId: hostUserId, receiverId: participantId, completion: { result in // 2
            do {
                let event = try result.get()
                print(">>> Event Id: \(event.id)") // 3
                self.config = makeConfig(userId: hostUserId, eventId: event.id) // 4
            } catch {
                print(">>> An error has ocurred while creating event")
            }
        })
    }
}

private func makeConfig(userId: String, eventId: String) -> Config {
    Config(
        userId: userId,
        eventId: eventId,
        title: "Demo event",
        subtitle: "08:00PM"
    )
}
```

1. We connect to SafeHello using our previous helper method indicating that we want to connect using the host id.

2. We request to create a new event.

3. We print the event id, which will come in handy later as we’re going to use it to input that event on the field.

4. Updated the config property, that’s all that is needed to launch the flow.

## Connect to an existing SafeHello session

Let’s update the `connectToExistingSafeHelloSession()` to the following: 

```swift
private func connectToExistingSafeHelloSession() {
    connectToSafeHello(with: participantId) { error in // 1
        guard error == nil else { return }
        config = makeConfig(userId: participantId, eventId: eventId) // 2
    }
}
```

1. We connect to SafeHello using our hardcoded participant Id

2. We create a configuration that includes the participant id and a provided event id by the user (for this sample, the event id is coming from a text field, but that value could come from your model or any API requests).

## Run the app and test the flow

At this point, we finished the integration of SafeHello SDK into our app, the final step left is to run the app and check our flow. Run two instances of the app on two simulators (you can use your real device if you want to).

One device will play as the host (the one that will create a SafeHello session) and the other one as the participant (the one that will connect to an existing SafeHello Session).

1. On the host’s simulator tap the "Create a new SafeHello session" button. After connection, the SafeHello flow will be shown and the `eventId` printed on the debugger console. 

2. On the participant’s simulator, enter the `eventId` that was previously shown on the console and tap the "Connect to existing SafeHello session" button. After connection, the SafeHello flow will be displayed.

## Conclusion

In this guide, we explored how easy was to integrate SafeHello into an application using Swift Package Manager (SPM) and also how to request a connection to the server and launch the SafeHello flow on a SwiftUI application.
