## Introduction

Hi, and welcome to the third major release of **Networking**. Jumping from 0.x.x to 1.0.0 was a matter of how mature the project was, before jumping to 1.0.0 the library was tested in 3 big production apps, received a lot of feedback from the developers and was ready to receive input from the world. Among other things, the jump to 1.0.0 brought a lot of attention, especially from [iOSDevWeekly](https://iosdevweekly.com/issues/251) and [CocoaControls](https://www.cocoacontrols.com/controls/networking).

The jump to 2.0.0 was mainly the conversion of the whole codebase to Swift 3. The jump was easy, mainly since a lot of the core APIs were left as untouched as possible to ease the jump to Swift 3, this of course meant that some parts of **Networking** didn't feel very _swifty_. After 3 months of 2.0.0 we have refined **Networking**, refactored the internals, improved the unit tests and now we're ready to delete all the deprecated methods and make the big jump to 3.0.0.

Things that you need to change in order to use **Networking** 3.

## Authentication
We have changed the authentication methods to be easier to understand and to increase readability.

### Basic Auth

```swift
let networking = Networking(baseURL: baseURL)

// Before
networking.authenticate(username: "user", password: "passwd")

// After
networking.setAuthorizationHeader(username: "user", password: "passwd")
```

### Bearer Token

```swift
let networking = Networking(baseURL: baseURL)
// Before
networking.authenticate(token: "hi-mom")

// After
networking.setAuthorizationHeader(token: "hi-mom")
```

### Custom Authorization Header

```swift
let networking = Networking(baseURL: baseURL)

// Before
networking.authenticate(headerValue: "hi-mom")

// After
networking.setAuthorizationHeader(headerValue: "hi-mom")
```

```swift
let networking = Networking(baseURL: baseURL)

// Before
networking.authenticate(headerKey: "Anonymous-Token", headerValue: "hi-mom")

// After
networking.setAuthorizationHeader(headerKey: "Anonymous-Token", headerValue: "hi-mom")
```

## Method calls

The Swift API naming guidelines state that the methods should be lowercase.

```swift
// Before
networking.GET(...) { ...
networking.POST(...) { ..
networking.PUT(...) { ...
networking.DELETE(...) { ...

// After
networking.get(...) { ...
networking.post(...) { ..
networking.put(...) { ...
networking.delete(...) { ...
```

## Synchronous methods

A few methods that were asynchronous, weren't really meant to be async, having them like that actually made things a bit more complex and cumbersome, so we converted them to sync calls.

#### Before

```swift
// Before
networking.imageFromCache("/imagepath") { image in
    //...
}

// After
let image = networking.imageFromCache()
```

```swift
// Before
networking.dataFromCache("/videopath") { data in 
    //...
}

// After
let data = networking.dataFromCache("/videopath")
```

```swift
// Before
networking.cancelAllRequests {
    // Finished cancelling all requests
}

// After
networking.cancelAllRequests()

// Before
networking.cancelGET("/get") {
    // Finished cancelling GET "/get"  requests
}

// After
networking.cancelGET("/get")

// Before
networking.cancelPOST("/post") {
    // Finished cancelling GET "/post"  requests
}

// After
networking.cancelPOST("/post")

// Before
networking.cancelPUT("/put") {
    // Finished cancelling PUT "/put"  requests
}

// After
networking.cancelPUT("/put")

// Before
networking.cancelDELETE("/delete") {
    // Finished cancelling DELETE "/delete"  requests
}

// After
networking.cancelDELETE("/delete")
```

## The Result type

If you aren't familiar with the [Result](https://github.com/3lvis/Networking/blob/master/Sources/Result.swift) type, is what most networking libraries are using these days to deal with the awful amount of optional and unwrappings that we have to deal when doing networking. Before the [Result](https://github.com/3lvis/Networking/blob/master/Sources/Result.swift) type we had this problem:

```swift
// The old day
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

Now, we don't have to do it like that, leveraging in the Result type fixes this problem, the [Result](https://github.com/3lvis/Networking/blob/master/Sources/Result.swift) type is an enum that has two cases: `success` and `failure`. The `success` case has a response, the `failure` case has an error and a response, none of these ones are optionals, no more unwrapping!

Here's how to use it:

```swift
// The best way
let networking = Networking(baseURL: "http://fakerecipes.com")
networking.get("/recipes") { result in
    switch result {
    case .success(let response):
        // We know we'll be receiving an array with the best recipes, so we can just do:
        let recipes = json.array // BOOM, no optionals

        // If we need headers or response status code we can use the HTTPURLResponse for this.
        let headers = response.allHeaderFields // [String: Any]
    case .failure(let json, let response, let error):
        // Our backend developer told us that they will send a json with some
        // additional information on why the request failed, this will be a dictionary.
        let json = response.dictionaryBody // BOOM, no optionals here [String: Any]

        // We want to know the headers of the failed response.
        let headers = response.allHeaderFields // [String: Any]

        // And we can do whatever we do to handle the (non-optional) error
        let errorCode = error.code
    }
}
```
