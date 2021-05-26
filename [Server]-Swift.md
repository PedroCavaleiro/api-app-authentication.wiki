## Dependencies

_No dependencies required_

## Using API APP Authentication Library with an Swift written server

The example provided below is using [Vapor](https://vapor.codes/) Server

First and foremost add the `AppAuth.swift` file to your project, import it in the required files and initialize the library

```swift
import Fluent // not required for this library, it's only part of the example
import Vapor  // not required for this library, it's only part of the example
import AppAuthenticationServer

struct YourController: RouteCollection {
    let app: Application
    let appAuth: AppAuthenticationServer

    init(app: Application) {
        self.app = app
        // during the initialization of the class we must pass a dictionary containing the APPID and APPKey
        // we assume that `apps` is a existing dictionary with the appid and appkey this should be fetched from the database
        // this initialization should be performed before the request
        do {
            self.appAuth = try AppAuthenticationServer(authorizedApps: apps)
        catch AppAuthenticationServer.CompareErrors.NoAppsProvided {
            print("no authorized apps")
        }
    }

}
```

Now that we have the library initialized we can start using it, you might want to create a middleware for this stage, we will not be creating one in this example so in one of the endpoints

```swift
// method with body (in this example a POST)
private func loginUser(_ req: Request) throws -> EventLoopFuture<Response> {
    // This conversion is required because Vapor gives us an array of type HTTPHeaders this converts them into `[String: String]`
    // as required by the library.
    var headers = Dictionary(uniqueKeysWithValues: req.headers.map { ($0.name, $0.value) })
    // This holds the post data for the login data, as it comes in json we can decode it immediately and pass it to the body argument
    let loginData = try req.content.decode(LoginRequest.self)
    
    do {
        try self.appAuth.authenticateApp(headers: headers, body: loginData, method: .POST)
    }
    catch AppAuthenticationServer.AuthenticationError.AppIdNotFound { print("app id not found") }
    catch AppAuthenticationServer.AuthenticationError.InvalidChallenge { print("invalid challenge") }
    catch AppAuthenticationServer.AuthenticationError.HeadersNotFound(let missingHeader) { print("Missing headers \(missingHeader.rawValue)") }
}

// method without body (in this example a GET)
private func getEmail(_ req: Request) throws -> EventLoopFuture<Response> {
    // This conversion is required because Vapor gives us an array of type HTTPHeaders this converts them into `[String: String]`
    // as required by the library.
    var headers = Dictionary(uniqueKeysWithValues: req.headers.map { ($0.name, $0.value) })

    do {
        try self.appAuth.authenticateApp(headers: headers, method: .GET)
    }
    catch AppAuthenticationServer.AuthenticationError.AppIdNotFound { print("app id not found") }
    catch AppAuthenticationServer.AuthenticationError.InvalidChallenge { print("invalid challenge") }
    catch AppAuthenticationServer.AuthenticationError.HeadersNotFound(let missingHeader) { print("Missing headers \(missingHeader.rawValue)") }
}
```

_**Page Under construction**_