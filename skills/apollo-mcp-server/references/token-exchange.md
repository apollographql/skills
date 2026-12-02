# Rhai Token Exchange

## Overview

A client often connects to Apollo MCP Server with a token issued for the MCP server, while the upstream GraphQL API expects a token issued for itself. [OAuth 2.0 Token Exchange (RFC 8693)](https://www.rfc-editor.org/rfc/rfc8693.html) lets the server trade the client's token for an API-scoped token at the authorization server before each tool call.

Apollo MCP Server does not support token exchange natively. Implement it in the `on_execute_graphql_operation` Rhai hook.

## How It Works

For each tool call, the hook:

1. Reads the client's bearer token from `ctx.incoming_request`
2. Sends a form-encoded token exchange request to the authorization server with `Http::post`
3. Replaces the outgoing `Authorization` header with the token it receives

The client's token is only available with the `streamable_http` transport. Configure [auth](auth.md) so the server validates the client's token before the script sends it to the authorization server.

## Environment Variables

| Variable | Description |
|----------|-------------|
| `TOKEN_EXCHANGE_URL` | Authorization server's token endpoint |
| `TOKEN_EXCHANGE_CLIENT_ID` | Client ID for the token endpoint |
| `TOKEN_EXCHANGE_CLIENT_SECRET` | Client secret for the token endpoint |
| `TOKEN_EXCHANGE_AUDIENCE` | Audience for the new token (your API's identifier) |
| `TOKEN_EXCHANGE_BASIC_CREDENTIALS` | Only for HTTP Basic client authentication: Base64 of `client_id:client_secret`, each part form-encoded first. Replaces the client ID and secret in the body |

## Example Script

```rhai
let token_url = Env::get("TOKEN_EXCHANGE_URL");
let client_id = Env::get("TOKEN_EXCHANGE_CLIENT_ID");
let client_secret = Env::get("TOKEN_EXCHANGE_CLIENT_SECRET");
let audience = Env::get("TOKEN_EXCHANGE_AUDIENCE");

fn percent_encode_char(ch) {
    let hex = "0123456789ABCDEF";
    let bytes = ch.to_string().to_blob();
    let encoded = "";
    for i in 0..bytes.len() {
        let byte = bytes[i];
        encoded += "%";
        encoded += hex[byte / 16];
        encoded += hex[byte % 16];
    }
    encoded
}

fn form_escape(text) {
    let unreserved = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-._~";
    let escaped = "";
    for ch in text {
        if unreserved.contains(ch) {
            escaped += ch;
        } else {
            escaped += percent_encode_char(ch);
        }
    }
    escaped
}

fn form_encode(params) {
    let body = "";
    for key in params.keys() {
        if body != "" { body += "&"; }
        body += form_escape(key);
        body += "=";
        body += form_escape(params[key].to_string());
    }
    body
}

fn on_execute_graphql_operation(ctx) {
    let inbound = ctx.incoming_request.headers["authorization"];
    if inbound.sub_string(0, 7).to_lower() != "bearer " {
        throw #{ message: "Missing bearer token", code: ErrorCode::INVALID_REQUEST };
    }

    let body = form_encode(#{
        grant_type: "urn:ietf:params:oauth:grant-type:token-exchange",
        subject_token: inbound.sub_string(7),
        subject_token_type: "urn:ietf:params:oauth:token-type:access_token",
        requested_token_type: "urn:ietf:params:oauth:token-type:access_token",
        audience: audience,
        client_id: client_id,
        client_secret: client_secret
    });

    let response = Http::post(token_url, #{
        headers: #{
            "content-type": "application/x-www-form-urlencoded",
            "accept": "application/json"
        },
        body: body,
        timeout: 5
    }).wait();

    if response.status != 200 {
        let oauth_errors = [
            "invalid_request", "invalid_client", "invalid_grant",
            "unauthorized_client", "unsupported_grant_type",
            "invalid_scope", "invalid_target"
        ];
        let error = "other";
        try {
            let code = response.json().error;
            if oauth_errors.contains(code) { error = code; }
        } catch {}
        print(`token exchange failed: status=${response.status} error=${error} trace_id=${ctx.trace_id}`);
        throw #{ message: "Token exchange failed", code: ErrorCode::INTERNAL_ERROR };
    }

    let token = response.json().access_token;
    if type_of(token) != "string" {
        throw #{ message: "Token exchange response has no access_token", code: ErrorCode::INTERNAL_ERROR };
    }

    ctx.headers["authorization"] = "Bearer " + token;
}
```

## Adapting the Script

- **Form encoding**: RFC 8693 requires `application/x-www-form-urlencoded`. The script encodes each value with `form_escape`. Do not build the body by joining raw strings — a token or secret containing `+`, `&`, `=`, or `%` would be sent with a different meaning.
- **HTTP Basic auth**: If your authorization server requires HTTP Basic client authentication, remove `client_id` and `client_secret` from the body and send an `Authorization` header instead. Rhai has no Base64 function, so Base64-encode `client_id:client_secret` (each part form-encoded first) outside the server and store it in `TOKEN_EXCHANGE_BASIC_CREDENTIALS`:

  ```rhai
  let basic_credentials = Env::get("TOKEN_EXCHANGE_BASIC_CREDENTIALS");

  // In the hook, in the options passed to `Http::post`:
  headers: #{
      "authorization": "Basic " + basic_credentials,
      "content-type": "application/x-www-form-urlencoded",
      "accept": "application/json"
  },
  ```

- **Request parameters**: Authorization servers differ in which optional parameters they accept (`audience`, `resource`, `scope`, `requested_token_type`). Add or remove entries in the map passed to `form_encode` to match yours.

## Security

> **Security: Never log tokens.** Do not `print` the subject token, the exchanged token, the client secret, or the token endpoint's response body. The server writes `print` output to logs, and an error response can echo back what the request sent.

## Limitations

- **One exchange per tool call**: The hook runs once per tool call. A script cannot cache the exchanged token between requests — writes to top-level variables are discarded when the hook returns.
- **Concurrent hooks run in parallel**: A slow token endpoint delays only the tool call waiting on it. Set `timeout` to bound that delay.
- **Saved headers take precedence**: An operation saved with its own `Authorization` header (e.g., from a GraphOS operation collection) sends that value instead of the exchanged token. Remove `Authorization` from operations that should use the exchanged token.
- **Expression complexity**: Building the request body in one long expression can fail with `Expression exceeds maximum complexity`. Keep the body built across multiple statements and the inner loop in `percent_encode_char`.

## Ground Rules

- ALWAYS configure `transport.auth` so the server validates the client's token before the script forwards it
- ALWAYS use `form_escape` for every value in the token exchange body
- NEVER log tokens, secrets, or the token endpoint's full response body
