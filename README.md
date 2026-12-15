# mr_server

A small HTTP/1.1 server library for Rust, built from scratch on `std::net` with an Express-style routing API.

It started as a way to learn how HTTP works by writing the parts by hand: parsing requests off a raw `TcpStream`, building responses byte by byte, and routing on top. It is a learning project and is **not production-ready** (see [Limitations](#limitations)).

## Features

- Request parsing: start line, headers (names lowercased, values kept as sent), and bodies read by `Content-Length`
- Express-style router with `get`, `post`, `put`, `patch`, `delete`, `head`, `options`, `query`, `connect` and `trace`
- Automatic `404 Not Found` and `405 Method Not Allowed` (with an `Allow` header)
- Response helpers: JSON responses via `serde`, and shortcuts for common error statuses
- Typed errors (`ParseError`, `ResponseError`) with no panics on bad input
- Header validation on responses, including protection against CR/LF header injection

## Getting started

`mr_server` is not published on crates.io yet. Add it as a path or git dependency, along with `serde` for JSON bodies:

```toml
[dependencies]
mr_server = { path = "../mr-server" }
# or: mr_server = { git = "<repository url>" }
serde = { version = "1", features = ["derive"] }
```

It uses `let ... else`, so you need Rust 1.65 or newer.

## Example

```rust
use mr_server::{HttpResponse, Router, Server};
use serde::Serialize;

#[derive(Serialize)]
struct Student {
    name: String,
    age: u8,
}

fn main() {
    let mut router = Router::new();

    router.get("/student", |_req| {
        let student = Student {
            name: "Ada".to_string(),
            age: 20,
        };
        HttpResponse::json(&student).unwrap_or_else(|_| HttpResponse::internal_server_error())
    });

    let server = Server::new("127.0.0.1:3000", move |req| router.handle(req));

    if let Err(e) = server.listen() {
        eprintln!("failed to start server: {e}");
    }
}
```

Try it:

```sh
curl -i localhost:3000/student            # 200 with a JSON body
curl -i localhost:3000/nothing            # 404 Not Found
curl -i -X POST localhost:3000/student    # 405 Method Not Allowed, with "allow: GET"
```

## Reading a request

A handler receives a `&HttpRequest` and returns an `HttpResponse`:

```rust
router.post("/echo", |req| {
    let body = String::from_utf8_lossy(req.body());
    println!("{} {} -> {} bytes", req.method().as_str(), req.path(), req.body().len());

    if let Some(content_type) = req.headers().get("content-type") {
        println!("content-type: {content_type}");
    }

    HttpResponse::json(&body.to_string()).unwrap_or_else(|_| HttpResponse::internal_server_error())
});
```

| Method | Returns |
| --- | --- |
| `req.method()` | `&RequestMethod` (use `.as_str()` for `"GET"`, `"POST"`, ...) |
| `req.path()` | `&str`, exactly as sent (includes the query string, if any) |
| `req.headers()` | `&RequestHeaders`; `.get("name")` is case-insensitive |
| `req.body()` | `&[u8]` |

## Building responses

| Constructor | Status |
| --- | --- |
| `HttpResponse::json(&value)` | 200, `content-type: application/json` (returns a `Result`) |
| `HttpResponse::with_status(code, headers)` | any code; extra headers override the defaults |
| `HttpResponse::bad_request()` | 400 |
| `HttpResponse::not_found()` | 404 |
| `HttpResponse::method_not_allowed(allowed)` | 405 with an `Allow` header |
| `HttpResponse::internal_server_error()` | 500 |
| `HttpResponse::method_not_implemented()` | 501 |

`date`, `connection` and `content-length` are set for you.

## How routing works

- A route is a method plus an **exact path**. `/user` does not match `/user/5` or `/users`.
- The query string is ignored when matching, so `/student?id=5` reaches the `/student` handler (use `req.path()` if you need to read the query yourself).
- If the path exists but not for the request's method, the router answers `405` and lists the allowed methods.
- If the path does not exist at all, the router answers `404`.
- Registering the same method and path twice replaces the earlier handler.

`Server` takes a single handler, `Fn(&HttpRequest) -> HttpResponse`. `Router::handle` is one, which is why the example wraps it in a closure. You can also pass any closure that does its own routing.

What the server does with a connection:

| Situation | Result |
| --- | --- |
| Valid request | Handler's response |
| Unsupported HTTP method | `501 Not Implemented` |
| Malformed request (bad start line, bad `Content-Length`, short body) | `400 Bad Request` |
| Client disconnects before sending a full request | Nothing is sent |

## Project layout

```
src/
  lib.rs               public exports
  errors/              ParseError, ResponseError
  http/
    requests.rs        request parsing and accessors
    responses.rs       response building and serialization
    router.rs          method + path routing
    server.rs          TcpListener loop and per-connection handling
```

## Limitations

This is an early-stage project. Things it does not do yet:

- **One connection at a time.** There is no threading or async; a slow client blocks everyone else.
- **No keep-alive.** Every response is sent with `connection: close`.
- **No timeouts.** A client that connects and sends nothing will block the server.
- **No size limits** on request lines, headers, or bodies.
- **No chunked request bodies** (`Transfer-Encoding: chunked`).
- **No path parameters** (`/user/:id`) and no query-string parsing.
- **No TLS.**
- Duplicate request headers overwrite each other instead of being combined.

Do not expose it directly to untrusted networks.

## Roadmap

- [ ] Keep-alive connections
- [ ] Read timeouts and request size limits
- [ ] Thread-per-connection, then a thread pool
- [ ] Path parameters and query-string parsing
- [ ] Shared `Headers` type for requests and responses
- [ ] Response builder (set headers and body after creation)
- [ ] Unit and integration tests

## License

No license has been chosen yet.
