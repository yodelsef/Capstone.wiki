# Overview
The Network Forecasting project will take shape in the form of a WebApp. This is the modern standard for tools, which I feel was mostly driven by the move to cloud infrastructure and the SaaS model. 

## Defining the WebApp
### Core Features
1. Packet captures
2. Computation of key traffic metrics
3. Prediction of future key traffic metrics
4. Network capacity/demand metrics
5. Anomaly detection

## Defining the Stack
* Language - Rust
* Framework - axum
* Database - MongoDB (NoSQL)
* Frontend UI - HTML5/CSS3/JavaScript

## Hosting
Hosting would likely be done via AWS or another cloud service. However, until testing is complete, I will not be utilizing any cloud services.

# axum
The WebApp framework I am using for this project is [axum](https://docs.rs/axum/latest/axum/).

Some of the notable advantages of `axum` are as follows:
* Built on top of `tokio` (async runtime for Rust), which allows for high efficiency, especially when supporting multiple connections at once
* Robust router for directing web requests to handlers
* Uses `hyper` as its underlying HTTP library, which is a low-level HTTP implementation in Rust
* "Takes full advantage of the [tower](https://crates.io/crates/tower) and [tower-http](https://crates.io/crates/tower-http) ecosystem of middleware, services, and utilities."
* Simple and predictable error handling that make it easy to convert errors into responses

## Essential Concepts

### Routing

`Router` is the type that is used to route a specific URL path to a handler. 

Example from axum documentation:
```
let app = Router::new()
    .route("/", get(root))
    .route("/foo", get(get_foo).post(post_foo))
    .route("/foo/bar", get(foo_bar));
```
>💡 Where `root`, `get_foo`, `post_foo`, and `foo_bar` are handlers

### Handlers

A `handler` is an async function that accepts zero or more `extractors` as arguments, and returns something that can be converted into a response.

Handlers are where the application logic is defined. 
>💡 axum applications are built by routing between handlers.

Example from axum documentation:
```
// Handler that immediately returns an empty `200 OK`
// response with a plain text body.
async fn string_handler() -> String {
    "Hello, World!".to_string()
}
```

### Extractors

`Extractors` are how we pick apart a request for the information that the handler will need. An `extractor` is a type that implements [FromRequest](https://docs.rs/axum/latest/axum/extract/trait.FromRequest.html) or [FromRequestParts](https://docs.rs/axum/latest/axum/extract/trait.FromRequestParts.html).

Example from axum documentation:
```
use axum::extract::Path;

// `Path` gives you the path parameters and deserializes them.
async fn path(Path(user_id): Path<u32>) {}
```


### Responses

A response is returned by the handler. Any type that implements [IntoResponse](https://docs.rs/axum/latest/axum/response/trait.IntoResponse.html) can be returned by a handler.

Example from axum documentation:
```
async fn plain_text() -> &'static str {
    "foo"
}
```
>💡 `&'static` represents an immutable reference with a lifetime. Lifetimes in Rust are used to make sure that a reference does not outlive the data it refers to. `'static` is the longest possible lifetime, where the reference is allowed to live for the entire duration of the program. String literals (and other literal constants) will have a `'static'` lifetime because they are baked into the final program.

### Error Handling

Errors do not generally need to be handled in axum when only using async functions as handlers. You may need to do some error handling if you are embedding a general `Service` (or more than one), or using middleware. If this is the case, errors could be produced, and axum needs to know how to convert the error into a response. 

Error handling documentation: [axum::error_handling](https://docs.rs/axum/latest/axum/error_handling/index.html)

### Middleware

Middleware can enable functionality in axum. Some of the advantages are as follows (ChatGPT helped with parts of this):

* Request Processing: Middleware can inspect, modify, or even reject incoming requests before they reach the main business logic of the application. This is useful for tasks like request logging, authentication, and authorization.
* Response Processing: Similar to request processing, middleware can modify outgoing responses. This can be used to add standard headers, compress responses, or handle errors globally.
* Cross-cutting Concerns: Middleware offers a centralized way to handle concerns that are not part of the core business logic but are necessary for the application's overall functionality. Examples include logging, security checks (such as CSRF protection), and session management.
* Metrics and Monitoring: Middleware can collect data about request handling, such as timing information, which can be used for monitoring and performance tuning.
* Third-party Integrations: such as OAuth providers or API gateways, which abstracts away the complexities of these integrations from the core application logic.

Considering I am using MongoDB, it is possible that middleware will become necessary for my end product. 

>💡 More advanced concepts like state sharing/`State` extractor, request extensions, and closure captures may be covered later



# Prereqs
>💡 Assuming Rust is already properly set up and a project has already been created.

Define crates in the `Cargo.toml` file. Note, I must enable tokio's `macros` and `rt-multi-thread` features (or can enable all features via `full`). 
```
[dependencies]
axum = "0.7.4"
tokio = { version = "1.36.0", features = ["full"] }
tower = "0.4.13"
```

The "Hello World" of axum is as follows:
```
use axum::{
    routing::get,
    Router,
};

#[tokio::main]
async fn main() {
    // build our application with a single route
    let app = Router::new().route("/", get(|| async { "Hello, World!" }));

    // run our app with hyper, listening globally on port 3000
    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

# Transferring Capture
My first iteration of the capture program is a command-line tool which requires two user interactions:
1. Pick the interface
2. Specify number of packets to capture
>💡 Specifying the number of packets is purely for testing purposes for my project

It is important to keep these user interactions in mind because we will need to alter the WebApp to not just display information, but also to receive information. 

## Troubleshooting Handlers
One major issue was with both of my functions that received the HTML forms as parameters. 

Rust is not very good at giving good error messages for axum's handlers, which is why there was a `#[debug_handler]` macro created for this purpose. It instantly told me what the issue was:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/a268f817-5525-4661-8331-8f9acb037262)
>💡 Pretty neat!!


### Deleting Generated Packets
Pretty easy to delete all generated packets by specifying timestamp w/ regex:
```
db.packets.deleteMany({
  "timestamp": {
    $regex = '^2024-04-07'
  }
})
```

For example, I just generated 50 packets:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/df031fcf-22c1-49c0-a9d4-e347bd7bd235)


