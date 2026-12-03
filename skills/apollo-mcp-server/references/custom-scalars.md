# Custom Scalars

## Overview

Apollo MCP Server maps GraphQL custom scalars to JSON Schema types using a configuration file. Without a mapping, a custom scalar produces an unconstrained schema `{}` with the scalar's description. Providing a mapping gives AI models accurate type information for tool parameters.

## Configuration

Point the config file at a JSON file containing your scalar mappings:

```yaml
custom_scalars: ./custom-scalars.json
```

## Mapping Format

The JSON file is an object with custom scalar names as keys and JSON Schema types as values:

```json
{
  "DateTime": { "type": "string" },
  "JSON": { "type": "object" },
  "BigInt": { "type": "integer" }
}
```

## Overriding Descriptions

Provide a `description` in the mapping to override the scalar's schema description:

```json
{
  "DateTime": {
    "type": "string",
    "description": "ISO 8601 date-time string (e.g., 2024-01-15T09:30:00Z)"
  }
}
```

Given this schema:

```graphql
"""
A date-time value
"""
scalar DateTime
```

The mapping's `description` takes precedence over `A date-time value` in the generated tool input schema.

## Effect on Tool Schemas

Custom scalar mappings affect:

- **Input schemas**: Operation variables using the scalar get the mapped JSON Schema type instead of `{}`
- **Output schemas**: When `overrides.enable_output_schema: true`, response fields using the scalar also get the mapped type
- **Parameter headers**: A variable using a custom scalar can be annotated with `param_headers` only if its mapping has type `string`, `integer`, or `boolean` with no `anyOf`, `oneOf`, `allOf`, or `$ref`

## Ground Rules

- ALWAYS provide mappings for custom scalars used in operation variables to give AI models accurate type constraints
- PREFER specific JSON Schema types over unconstrained `{}` for predictable tool behavior
