# Incremental Delivery Reference

## Table of Contents

- [Overview](#overview)
- [Schema setup](#schema-setup)
- [Client requirements](#client-requirements)
- [Response format](#response-format)
- [Limitations](#limitations)

## Overview

Apollo Server 6 fully supports incremental delivery with `@defer` and `@stream` directives using graphql v17. These directives allow clients to receive parts of a response incrementally, so slower fields do not delay the entire response.

## Schema setup

Incremental delivery in graphql v17 is opt-in. You must define the directives explicitly in your schema.

### Using SDL

Add the directive definitions to your schema:

```graphql
directive @defer(if: Boolean, label: String) on FRAGMENT_SPREAD | INLINE_FRAGMENT
directive @stream(if: Boolean, label: String, initialCount: Int = 0) on FIELD
```

### Using schema constructor

If you create the schema object directly, provide the directives to the constructor:

```typescript
import {
  GraphQLSchema,
  GraphQLDeferDirective,
  GraphQLStreamDirective,
  specifiedDirectives,
} from "graphql";

const schema = new GraphQLSchema({
  query,
  directives: [
    ...specifiedDirectives,
    GraphQLDeferDirective,
    GraphQLStreamDirective,
  ],
});
```

## Client requirements

Clients must include an `accept` header indicating support for multipart responses:

```
accept: multipart/mixed; incrementalSpec=v0.2, application/json
```

The `incrementalSpec=v0.2` parameter is required. If a client sends an operation using `@defer` or `@stream` without a matching `accept` header, Apollo Server responds with `406 Not Acceptable`.

Apollo Server 6 serves only the current (`incrementalSpec=v0.2`) format and does not support the older `deferSpec=20220824` format from pre-release graphql v17.

## Response format

Responses use `multipart/mixed` content type following the [Apollo incremental delivery specification v0.2](https://specs.apollo.dev/incremental/v0.2/).

### @defer example

Use `@defer` on fragment spreads or inline fragments to receive those fields after the initial response:

```graphql
query GetProduct($id: ID!) {
  product(id: $id) {
    name
    price
    ... @defer {
      reviews {
        rating
        comment
      }
    }
  }
}
```

The client receives `name` and `price` immediately. The `reviews` field arrives in a subsequent chunk.

### @stream example

Use `@stream` on list fields to receive list items incrementally:

```graphql
query GetProducts {
  products @stream(initialCount: 5) {
    name
    price
  }
}
```

The client receives the first 5 items immediately. Remaining items arrive in subsequent chunks.

### Conditional usage

Both directives support an `if` argument to conditionally enable incremental delivery:

```graphql
query GetProduct($id: ID!, $defer: Boolean!) {
  product(id: $id) {
    name
    ... @defer(if: $defer) {
      reviews {
        rating
      }
    }
  }
}
```

## Limitations

- Cannot combine batching (`allowBatchedHttpRequests`) with incremental delivery in the same request
- Incremental delivery responses are not cached by the cache control plugin
- Directives must be explicitly defined in the schema (not available by default in graphql v17)
- Apollo Server 6 does not support the legacy `deferSpec=20220824` response format
