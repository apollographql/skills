# Rhai Scripting

## Overview

Apollo MCP Server supports [Rhai](https://rhai.rs), a lightweight embedded scripting language for customizing server behavior at runtime. Rhai scripts hook into the request lifecycle to inspect and modify outgoing GraphQL requests without recompiling the server.

Common use cases:

- Forward authentication headers from MCP requests to your GraphQL endpoint
- Route requests to different GraphQL endpoints based on request properties
- Reject requests that fail custom validation

> **Security:** Treat Rhai scripts as trusted code. Scripts can read environment variables, make outbound HTTP requests, and change the endpoint or headers of outgoing GraphQL requests. Restrict write access to the script directory and review script changes before deploying.

## Setup

Create a `rhai/` directory with a `main.rhai` entry point:

```
your-project/
├── config.yaml
└── rhai/
    └── main.rhai
```

If `rhai/main.rhai` does not exist, the server starts normally without scripting. Configure a custom directory with:

```yaml
rhai:
  scripts: /config/rhai
```

## Lifecycle Hook: on_execute_graphql_operation

Called before every outgoing GraphQL HTTP request. Define the function in `main.rhai`:

```rhai
fn on_execute_graphql_operation(ctx) {
    ctx.headers["x-custom-header"] = "my-value";
}
```

### Context Object Properties

| Property | Type | Access | Description |
|----------|------|--------|-------------|
| `endpoint` | `String` | read/write | GraphQL endpoint URL for the request |
| `headers` | `HeaderMap` | read/write | HTTP headers for the outgoing request |
| `incoming_request` | `HttpParts` | read-only | Original HTTP request (streamable_http only) |
| `tool_name` | `String` | read-only | MCP tool that triggered this operation |
| `trace_id` | `String` | read-only | Current OpenTelemetry trace ID (32-char hex, or empty) |

### incoming_request Object

| Property | Type | Description |
|----------|------|-------------|
| `method` | `String` | HTTP method (e.g., `"POST"`) |
| `uri` | `String` | Request URI path (e.g., `"/mcp"`) |
| `headers` | `HeaderMap` | HTTP headers from the incoming request |

Empty when using `stdio` transport.

## Common Patterns

### Forward Auth Headers

```rhai
fn on_execute_graphql_operation(ctx) {
    let token = ctx.incoming_request.headers["authorization"];
    if token != "" {
        ctx.headers["x-forwarded-auth"] = token;
    }
}
```

### Route by Environment

```rhai
let region = Env::get("GRAPHQL_REGION");

fn on_execute_graphql_operation(ctx) {
    if region == "eu" {
        ctx.endpoint = "https://eu.api.example.com/graphql";
    }
}
```

### Require an Authorization Header

This only checks that the header is present. It does not validate the token. Use `transport.auth` (see auth.md) for real authentication.

```rhai
fn on_execute_graphql_operation(ctx) {
    if ctx.incoming_request.headers["authorization"] == "" {
        throw #{
            message: "Missing authorization header",
            code: ErrorCode::INVALID_REQUEST
        };
    }
}
```

## Error Handling

Use `throw` with a map containing `message` and `code`:

| Constant | Description |
|----------|-------------|
| `ErrorCode::INVALID_REQUEST` | Client error (missing header, bad input) |
| `ErrorCode::INTERNAL_ERROR` | Server error (default if no code provided) |

Throwing a non-map value logs the value server-side but returns a generic internal error to the client.

## Built-in Functions

### Env

| Function | Description |
|----------|-------------|
| `Env::get(name)` | Read environment variable (returns empty string if unset) |

### JSON

| Function | Description |
|----------|-------------|
| `JSON::parse(input)` | Parse JSON string into Rhai value |
| `JSON::stringify(value)` | Convert Rhai value to JSON string |

### Base64

| Function | Description |
|----------|-------------|
| `Base64::encode(input)` | Base64 encode using `STANDARD` alphabet |
| `Base64::encode(input, alphabet)` | Base64 encode using the given alphabet |
| `Base64::decode(input)` | Base64 decode using `STANDARD` alphabet. Throws on invalid Base64 or non-UTF-8 |
| `Base64::decode(input, alphabet)` | Base64 decode using the given alphabet. Throws on invalid Base64 or non-UTF-8 |

Alphabet constants (per RFC 4648):

| Constant | Description |
|----------|-------------|
| `Base64::STANDARD` | `+` and `/` with `=` padding (default) |
| `Base64::STANDARD_NO_PAD` | `+` and `/` without padding |
| `Base64::URL_SAFE` | `-` and `_` with `=` padding |
| `Base64::URL_SAFE_NO_PAD` | `-` and `_` without padding (used in JWTs) |

Decoding requires the input to match the alphabet exactly, including padding.

```rhai
fn on_execute_graphql_operation(ctx) {
    let auth = ctx.incoming_request.headers["authorization"];

    if auth.sub_string(0, 6).to_lower() == "basic " {
        try {
            let credentials = Base64::decode(auth.sub_string(6));
            let username = credentials.split(":")[0];
            log_info(`request from ${username}`);
        } catch (err) {
            log_warn(`malformed basic credentials: ${err}`);
        }
    }
}
```

### Logging

Write messages to the server's log at a chosen level.

| Function | Description |
|----------|-------------|
| `log_error(message)` | Log at `error` level |
| `log_warn(message)` | Log at `warn` level |
| `log_info(message)` | Log at `info` level |
| `log_debug(message)` | Log at `debug` level |
| `log_trace(message)` | Log at `trace` level |

A message can be any value. The server writes a message only when its level is at or above `logging.level`, so `log_debug` and `log_trace` messages don't appear at the default `info` level. Rhai's built-in `print` statement logs at the `info` level.

### Sha256

| Function | Description |
|----------|-------------|
| `Sha256::digest(input)` | Hex-encoded SHA-256 hash |

### Regex

| Function | Description |
|----------|-------------|
| `Regex::is_match(string, pattern)` | Test if pattern matches |
| `Regex::replace(string, pattern, replacement)` | Replace all matches (supports capture groups) |
| `Regex::matches(string, pattern)` | Return all matching substrings |

### Http

| Function | Description |
|----------|-------------|
| `Http::get(url)` / `Http::get(url, options)` | GET request, returns `Promise` |
| `Http::post(url)` / `Http::post(url, options)` | POST request, returns `Promise` |

Options: `headers` (Map), `body` (String), `timeout` (Integer, default 30s).

Call `.wait()` on the promise. Response has `.status` (Integer), `.text()` (String), `.json()` (Dynamic).

## Modules

Split scripts into multiple files:

```rhai
// rhai/main.rhai
import "helpers" as helpers;

fn on_execute_graphql_operation(ctx) {
    helpers::add_auth_headers(ctx);
}
```

## Global Variables

Top-level variables are available to every hook but are copied per invocation. Each hook gets its own copy. A value a hook writes to a variable is discarded when the hook returns. Hooks cannot carry state between requests.

Variables that a top-level closure captured are also copied per invocation, so concurrent calls never read each other's values.

Hooks for concurrent requests run in parallel. Do not write hooks that assume they run to completion before the next request's hook starts.
