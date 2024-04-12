Notes on this page were based on [Decrusting the axum crate - Jon Gjengset](https://www.youtube.com/watch?v=Wnb_n5YktO8)

# axum
Web framework that only really provides routing and request handlers. All of the middleware is handled through the `tower::Service` trait.

## Ecosystem Dependencies
`hyper` takes care of the protocol level HTTP parsing. 

`tracing` is used for logging.

`matchit` used for matching routes.

`tower`

`tokio`

## HTTP Methods
`axum::routing` supports many HTTP methods, found [here](https://docs.rs/axum/latest/axum/routing/index.html)
>💡 You can use `MethodFilter` to bundle methods (for example, a route can take a get OR post)

If you try to browse to a location with an invalid method, you get a `405 Method Not Allowed` error.

## Panics
Panics are isolated per `tokio` tasks. This means that, when a handler panics, it does not crash the entire web server.

If a panic occurs in a handler, only that async task panics. You can call the handler properly right after a panic, and it will process as normal.

There is also middleware that can catch panics and produce a response.

## MethodRouter
Methods like `GET`, `POST`, etc, are actually an `axum` re-export of the methods defined in `http`. These methods will return whats called a `MethodRouter`. 

The `MethodRouter` is what handles the HTTP request to properly call the handler function. It is like a middleware. 

## Response
Responses can be customized based on what is available under the [Response](https://docs.rs/axum/latest/axum/index.html#structs) module.

You can append headers, redirect, or just provide some HTML, just to name a few things.

## Prelude to tower::Service
When we build an app as follows:
```
axum::Server::bind(&addr)
    .server(app.into_make_service())
    .await
    .unwrap();
```

* `axum::Server` is actually just a re-export of `hyper::Server`
* `bind()` returns a `Builder` type
* `Builder` has a `serve()` method
* The `.await` will generally never return, as we are just serving instances of the service indefinitely
    * Can instead place a `.with_graceful_shutdown()` before the `.await`, which will return the await and unwrap
    * This opens up the opportunity to run more code after shutdown

The `serve()` method takes `make_service`. The important concept to understand here is that, when a new connection comes in, a new service is made specifically for that connection. Every request on that connection uses its own instance of the service.
>💡 A service MUST implement the `tower::Service` trait



# tower::Service

# Handler Trait And Its impls

# The State Extractor

# axum's Use of Other Crates

# Unstable Features

# State Requiring T: Clone

# FromRef

# Handling Custom HTTP Methods

# axum_extra