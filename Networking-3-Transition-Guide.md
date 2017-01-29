## Introduction

Hi, and welcome to the third major release of **Networking**. Jumping from 0.x.x to 1.0.0 was a matter of how mature the project was, before jumping to 1.0.0 the library was tested in 3 big production apps, received a lot of feedback from the developers and was ready to receive input from the world. Among other things, the jump to 1.0.0 brought a lot of attention, especially from [iOSDevWeekly](https://iosdevweekly.com/issues/251) and [CocoaControls](https://www.cocoacontrols.com/controls/networking).

The jump to 2.0.0 was mainly the conversion of the whole codebase to Swift 3. The jump was easy, mainly since a lot of the core APIs were left as untouched as possible to ease the jump to Swift 3, this of course meant that some parts of **Networking** didn't feel very _swifty_. After 3 months of 2.0.0 we have refined **Networking**, refactored the internals, improved the unit tests and now we're ready to delete all the deprecated methods and make the big jump to 3.0.0.

Things that you need to change in order to use **Networking** 3.

## Authentication
We have changed the authentication methods to be easier to understand and to increase readability.

### Basic Auth

#### Before

```swift
let networking = Networking(baseURL: baseURL)
networking.authenticate(username: "user", password: "passwd")
```

#### After

```swift
let networking = Networking(baseURL: baseURL)
networking.setAuthorizationHeader(username: "user", password: "passwd")
```

### Bearer Token

#### Before

```swift
let networking = Networking(baseURL: baseURL)
networking.authenticate(token: "hi-mom")
```

#### After

```swift
let networking = Networking(baseURL: baseURL)
networking.setAuthorizationHeader(token: "hi-mom")
```

### Custom Authorization Header

#### Before

```swift
let networking = Networking(baseURL: baseURL)
networking.authenticate(headerValue: "hi-mom")
```

```swift
let networking = Networking(baseURL: baseURL)
networking.authenticate(headerKey: "Anonymous-Token", headerValue: "hi-mom")
```

#### After

```swift
let networking = Networking(baseURL: baseURL)
networking.setAuthorizationHeader(headerValue: "hi-mom")
```

```swift
let networking = Networking(baseURL: baseURL)
networking.setAuthorizationHeader(headerKey: "Anonymous-Token", headerValue: "hi-mom")
```

## Method calls

The Swift API naming guidelines state that the methods should be lowercase.

#### Before

```swift
networking.GET(...) { ...
networking.POST(...) { ..
networking.PUT(...) { ...
networking.DELETE(...) { ...
```

##### After

```swift
networking.get(...) { ...
networking.post(...) { ..
networking.put(...) { ...
networking.delete(...) { ...
```

## Synchronous methods

A few methods that were asynchronous, weren't really meant to be async, having them like that actually made things a bit more complex and cumbersome, so we converted them to sync calls.

#### Before

```swift
networking.imageFromCache("/imagepath") { image in
}

networking.dataFromCache("/videopath") { data in
}
```

```swift
networking.cancelAllRequests {
    // Finished cancelling all requests
}

networking.cancelGET("/get") {
    // Finished cancelling GET "/get"  requests
}

networking.cancelPOST("/post") {
    // Finished cancelling GET "/post"  requests
}

networking.cancelPUT("/put") {
    // Finished cancelling PUT "/put"  requests
}

networking.cancelDELETE("/delete") {
    // Finished cancelling DELETE "/delete"  requests
}
```

#### After

```swift
let image = networking.imageFromCache()

let data = networking.dataFromCache("/videopath")
```

```swift
networking.cancelAllRequests()

networking.cancelGET("/get")
networking.cancelPOST("/post")
networking.cancelPUT("/put")
networking.cancelDELETE("/delete")
```

## The Result type

If you aren't familiar with the [Result](https://github.com/3lvis/Networking/blob/master/Sources/Result.swift) type, is what most networking libraries are using these days to deal with the awful amount of optional and unwrappings that we have to deal when doing networking. Before the [Result](https://github.com/3lvis/Networking/blob/master/Sources/Result.swift) type we had this problem:

```swift
let networking = Networking(baseURL: "http://httpbin.org")
networking.get("/get") { json, headers, error in // Both are optional
    if let error = error {
        // OK, now we can handle the error
    } else if let jsonArray = json as? [[String: Any]] {
        // A valid JSON! Yay!
    } else {
      // Oh god, this shouldn't be happening, what do we do?!
    }
}
```

Now, we don't have to do it like that, leveraging in the Result type fixes this problem, the [Result](https://github.com/3lvis/Networking/blob/master/Sources/Result.swift) type is an enum that has two cases: `success` and `failure`. The `success` case has a `JSON` and a `HTTPURLResponse`, the `failure` case has a `JSON`, a `HTTPURLResponse` and a `NSError` none of these ones are optionals, no more unwrapping!

Here's how to use it:

```swift
let networking = Networking(baseURL: "http://fakerecipes.com")
networking.get("/recipes") { result in
    switch result {
    case .success(let json, let response):
        // We know we'll be receiving an array with the best recipes, so we can just do:
        let recipes = json.array // BOOM, no optionals

        // If we need headers or response status code we can use the HTTPURLResponse for this.
        let headers = response.allHeaderFields // [String: Any]
    case .failure(let json, let response, let error):
        // Our backend developer told us that they will send a json with some
        // additional information on why the request failed, this will be a dictionary.
        let json = json.dictionary // BOOM, no optionals here [String: Any]

        // We want to know the headers of the failed response.
        let headers = response.allHeaderFields // [String: Any]

        // And we can do whatever we do to handle the (non-optional) error
        let errorCode = error.code
    }
}
```

And that's how we do things in **Networking** without optionals.
