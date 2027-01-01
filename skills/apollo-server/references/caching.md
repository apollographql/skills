# Caching Reference

## Table of Contents

- [@cacheControl directive](#cachecontrol-directive)
- [Dynamic cache hints](#dynamic-cache-hints)
- [Cache behavior calculation](#cache-behavior-calculation)
- [CDN caching](#cdn-caching)
- [Response cache plugin](#response-cache-plugin)
- [Disabling cache control](#disabling-cache-control)

## @cacheControl directive

Apollo Server 6 uses the `@cacheControl` directive to define cache control settings per field or type.

### Directive definition

You must add the following definitions to your schema. The cache control plugin validates this definition on startup.

```graphql
enum CacheControlScope {
  PUBLIC
  PRIVATE
}

directive @cacheControl(
  maxAge: Int
  scope: CacheControlScope!
  inheritMaxAge: Boolean
) on FIELD_DEFINITION | OBJECT | INTERFACE | UNION
```

> **Breaking change in v6:** The `scope` argument is now required (non-null). In v5, `scope` was optional and defaulted to `PUBLIC`. If your schema defines `@cacheControl` with a nullable `scope`, the cache control plugin throws an error on startup. To disable this validation, use `ApolloServerPluginCacheControl({ validateDirectiveDefinition: false })`.

### Field-level usage

```graphql
type Post {
  id: ID!
  title: String
  author: Author
  votes: Int @cacheControl(maxAge: 30, scope: PUBLIC)
  readByCurrentUser: Boolean! @cacheControl(maxAge: 10, scope: PRIVATE)
}
```

### Type-level usage

```graphql
type Post @cacheControl(maxAge: 240, scope: PUBLIC) {
  id: Int!
  title: String
  author: Author
}
```

Field-level settings override type-level settings.

### Arguments

| Name | Description |
|------|-------------|
| `maxAge` | Maximum time in seconds the cached value is valid. Default is `0`. |
| `scope` | `PUBLIC` (shared between users) or `PRIVATE` (user-specific). Required in v6. |
| `inheritMaxAge` | If `true`, inherits `maxAge` from parent field. Do not combine with `maxAge`. |

## Dynamic cache hints

Set cache hints in resolvers using `cacheControlFromInfo`:

```typescript
import { cacheControlFromInfo } from "@apollo/cache-control-types";

const resolvers = {
  Query: {
    post: (_, { id }, _, info) => {
      const cacheControl = cacheControlFromInfo(info);
      cacheControl.setCacheHint({ maxAge: 60, scope: "PRIVATE" });
      return find(posts, { id });
    },
  },
};
```

Dynamic hints override static schema hints.

### Restricting hints

Use `restrict` to tighten (but not relax) existing hints:

```typescript
const cacheControl = cacheControlFromInfo(info);
cacheControl.setCacheHint({ maxAge: 60, scope: "PRIVATE" });
cacheControl.cacheHint.restrict({ maxAge: 30, scope: "PUBLIC" });
// Result: maxAge=30 (more restrictive), scope=PRIVATE (kept, more restrictive)
```

## Cache behavior calculation

Response cache behavior uses the most restrictive settings across all fields:

- `maxAge` equals the lowest `maxAge` among all fields. If any field has `maxAge` of `0`, the response is not cached.
- `scope` is `PRIVATE` if any field is `PRIVATE`.

### Default maxAge

Fields default to `maxAge: 0` unless specified:
- Root fields (Query, Mutation, Subscription)
- Fields returning non-scalar types (object, interface, union)

Non-root scalar fields inherit `maxAge` from their parent.

### Custom default maxAge

```typescript
import { ApolloServerPluginCacheControl } from "@apollo/server/plugin/cacheControl";

const server = new ApolloServer({
  plugins: [ApolloServerPluginCacheControl({ defaultMaxAge: 5 })],
});
```

## CDN caching

Apollo Server sets `Cache-Control` headers automatically:

- Cacheable: `Cache-Control: max-age=60, private`
- Not cacheable: `Cache-Control: no-store`

A response is cacheable when all of the following are true:
- Non-zero `maxAge`
- Single response (not incremental delivery)
- No errors

For custom CDN headers, disable default headers and add your own via a plugin:

```typescript
new ApolloServer({
  plugins: [
    ApolloServerPluginCacheControl({ calculateHttpHeaders: false }),
    {
      async requestDidStart() {
        return {
          async willSendResponse(requestContext) {
            const { response, overallCachePolicy } = requestContext;
            const policyIfCacheable = overallCachePolicy.policyIfCacheable();
            if (policyIfCacheable && response.http) {
              response.http.headers.set(
                "cache-control",
                `max-age=0, s-maxage=${overallCachePolicy.maxAge}, ${policyIfCacheable.scope.toLowerCase()}`,
              );
            }
          },
        };
      },
    },
  ],
});
```

## Response cache plugin

Cache full responses in memory, Redis, or Memcached:

```typescript
import responseCachePlugin from "@apollo/server-plugin-response-cache";

const server = new ApolloServer({
  plugins: [responseCachePlugin()],
});
```

### Private response caching

Provide a `sessionId` function to cache `PRIVATE` responses per user:

```typescript
import responseCachePlugin from "@apollo/server-plugin-response-cache";

const server = new ApolloServer({
  plugins: [
    responseCachePlugin({
      sessionId: (requestContext) =>
        requestContext.request.http.headers.get("session-id") || null,
    }),
  ],
});
```

Without a `sessionId` function, `PRIVATE` responses are not cached.

## Disabling cache control

Disable header calculation but keep cache policy computation:

```typescript
import { ApolloServerPluginCacheControl } from "@apollo/server/plugin/cacheControl";

const server = new ApolloServer({
  plugins: [ApolloServerPluginCacheControl({ calculateHttpHeaders: false })],
});
```

Disable cache control entirely:

```typescript
import { ApolloServerPluginCacheControlDisabled } from "@apollo/server/plugin/disabled";

const server = new ApolloServer({
  plugins: [ApolloServerPluginCacheControlDisabled()],
});
```
