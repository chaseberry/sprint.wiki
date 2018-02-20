## Upgrading to 0.1.0 for HTTP

The two big changes are the upgrades to the Response Object and the SprintListener Interface.
The generic response lambda now only receives a Response Object instead of a Request + a Response.

### Response
* Now has a request val with the Responses associated Request
* Now is a Sealed Class with the following Subclasses

| Subclass | Meaning | Fields |
| -------- | ------- | ------ |
| `Success` | The server responded with a status code in the 200 block | statusCode, body, headers |
| `Failure` | The server responded with a status code not in the 200 block | statusCode, body, headers |
| `ConnectionError` | There was an error making the request | error |

Example
```kotlin

Sprint.get(
    "https://some.api/here"
){
    when(it){
        is Response.Success -> //We got it
        is Response.Failure ->  //Do something with it.statusCode
        is Response.ConnectionError -> //Do something with it.error
    }
}
```

### SprintListener
The `sprintSuccess` and `sprintFailure` functions have been replaced with `sprintResponseReceived(response: Response.ServerResponse)` and `sprintRequestError(response:Response.ConnectionError)` 


## Upgrading to 0.1.0 for WebSockets
* `disconnect()` can now be called from the connecting state
* Added a `resetConnection()` which will disconnect and reconnect without triggering an onDisconnect event
* WebSocketEvent is now a sealed class with Subclasses
* WebSocketEvent.Message now passes in a String, not a Response Object
* `shouldRetry` is now called from both onError and onDisconnect to check if it should retry the connction
* `shouldRetry` now takes a single argument, `RetryReason`
* `shouldRetry` is now called both before `doRetry()` and inside before `connect()` in case any outside state has changed during the sleep

