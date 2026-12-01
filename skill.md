---
name: lychee
description: OpenAPI 3.0 documentation generator with zod..
---

# Lychee

## Overview

**Lychee** is an OpenAPI 3.0 documentation generator for TypeScript that uses Zod schemas to automatically generate OpenAPI specifications. AI agents should use this library to create type-safe, documented API endpoints without manual OpenAPI writing.

**Key Purpose**: Enable code-first API documentation where Zod schemas serve as the source of truth for OpenAPI specs.

---

## Installation

```bash
npm install @loremus299/lychee zod
```

---

## Core API

### Entry Point

```typescript
import { Aril } from "@loremus299/lychee";
import { z } from "zod";
```

---

## Usage Patterns

### 1. Basic API Definition

```typescript
const aril = new Aril("3.0.0", {
	title: "My API",
	version: "1.0.0",
});

const api = aril
	.path("/users", "get", {
		summary: "List users",
		description: "Retrieve all users from the system",
	})
	.query(
		z.object({
			limit: z.number().describe("Maximum number of results"),
			offset: z.number().describe("Number of results to skip"),
		}),
	)
	.response(200, "OK", "application/json", UserSchema)
	.documentFunction({
		query: z.object({ limit: z.number(), offset: z.number() }),
		responses: {
			200: { zod: UserSchema, description: "OK", type: "application/json" },
		},
	});
```

### 2. Request Body

```typescript
const api = aril
	.path("/users", "post", {
		summary: "Create user",
	})
	.body("application/json", UserSchema, true, "User object")
	.response(201, "Created", "application/json", UserSchema)
	.documentFunction({
		body: UserSchema,
		responses: {
			201: {
				zod: UserSchema,
				description: "Created",
				type: "application/json",
			},
		},
	});
```

### 3. Path Parameters

```typescript
const api = aril
	.path("/users/{id}", "get", {
		summary: "Get user by ID",
	})
	.path(
		z.object({
			id: z.string().describe("User identifier"),
		}),
	)
	.response(200, "OK", "application/json", UserSchema)
	.documentFunction({
		path: z.object({ id: z.string() }),
		responses: {
			200: { zod: UserSchema, description: "OK", type: "application/json" },
		},
	});
```

### 4. Multiple Parameter Types

```typescript
const api = aril
	.path("/users", "get", {
		summary: "Search users",
	})
	.path(z.object({ id: z.string() })) // /users/{id}
	.query(z.object({ page: z.number(), limit: z.number() })) // ?page=1&limit=10
	.header(z.object({ "x-api-key": z.string() })) // X-API-Key: ...
	.response(200, "OK", "application/json", UserSchema)
	.documentFunction({
		path: z.object({ id: z.string() }),
		query: z.object({ page: z.number(), limit: z.number() }),
		header: z.object({ "x-api-key": z.string() }),
		responses: {
			200: { zod: UserSchema, description: "OK", type: "application/json" },
		},
	});
```

### 5. Middleware (Path Prefixes)

```typescript
const api = aril
  .middleware("/api/v1", {
    header: z.object({
      "x-api-key": z.string().describe("API key for authentication")
    })
  })
  .middleware("/v2", {
    query: z.object({
      format: z.enum(["json", "xml"]).describe("Response format")
    })
  })
  .path("/users", "get", {
    summary: "Get users (v1/v2 compatible)"
  })
  .response(200, "OK", "application/json", UserSchema)
  .documentFunction({ ... });
```

**Result**: Full path `/api/v1/v2/users` with merged schema configurations.

---

## Class Reference

### `Aril` - OpenAPI Document Builder

| Method         | Parameters                                    | Returns          | Description                            |
| -------------- | --------------------------------------------- | ---------------- | -------------------------------------- |
| Constructor    | `(openapi: string, info: InfoObject)`         | `void`           | Initialize with version and API info   |
| `docs`         | -                                             | `OpenAPI`        | Getter for underlying OpenAPI document |
| `servers()`    | `(servs: OpenAPIServer[])`                    | `void`           | Add API server URLs                    |
| `path()`       | `(path: string, method: Method, meta: {...})` | `ArilOperation`  | Define an API endpoint                 |
| `middleware()` | `(prefix: string, config: OperationConfig)`   | `ArilMiddleware` | Create middleware for path prefixes    |

### `ArilOperation` - Operation Builder

| Method               | Parameters                                                                     | Description                   |
| -------------------- | ------------------------------------------------------------------------------ | ----------------------------- |
| `response()`         | `(status: number, description: string, type: string, zod: z.ZodType)`          | Single response definition    |
| `responses()`        | `(res: Record<number, { description: string; type: string; zod: z.ZodType }>)` | Multiple responses            |
| `body()`             | `(type: string, zod: z.ZodType, required?: boolean, description?: string)`     | Request body                  |
| `path()`             | `(zod: z.ZodObject)`                                                           | Path parameters               |
| `query()`            | `(zod: z.ZodObject)`                                                           | Query parameters              |
| `header()`           | `(zod: z.ZodObject)`                                                           | Header parameters             |
| `cookie()`           | `(zod: z.ZodObject)`                                                           | Cookie parameters             |
| `apply()`            | `(config: OperationConfig)`                                                    | Apply operation configuration |
| `documentFunction()` | `<...>(fn: (...args) => Promise<Res>)`                                         | Type-safe function decorator  |

### `ArilMiddleware` - Middleware Builder

| Method         | Parameters                                    | Description                           |
| -------------- | --------------------------------------------- | ------------------------------------- |
| `path()`       | `(path: string, method: Method, meta: {...})` | Define operation with prefix          |
| `middleware()` | `(prefix: string, config: OperationConfig)`   | Nested middleware with schema merging |

---

## Types Reference

### Core Types

```typescript
type Method =
	| "get"
	| "put"
	| "post"
	| "delete"
	| "options"
	| "head"
	| "patch"
	| "trace";

type In = "path" | "query" | "header" | "cookie";
```

### InfoObject

```typescript
interface InfoObject {
	title: string;
	description?: string;
	version: string;
}
```

### OpenAPIServer

```typescript
interface OpenAPIServer {
	url: string;
	description?: string;
}
```

### OperationConfig

```typescript
type OperationConfig = {
	path?: z.ZodObject;
	query?: z.ZodObject;
	header?: z.ZodObject;
	cookie?: z.ZodObject;
	body?: {
		type: string;
		description?: string;
		required?: boolean;
		zod: z.ZodType;
	};
	responses?: Record<
		number,
		{ description: string; type: string; zod: z.ZodType }
	>;
};
```

---

## Zod Schema Requirements

For schemas to work with lychee, they must provide:

### 1. `meta()` Method

```typescript
const schema = z.object({
	name: z.string().meta({
		description: "User name",
		example: "John Doe",
	}),
});
```

### 2. `toJSONSchema()` Method

Lychee uses `zod.toJSONSchema({ target: "openapi-3.0" })` internally. Ensure your Zod schemas support this.

---

## Best Practices

### 1. Always Use `documentFunction()`

```typescript
// ✅ Recommended - gets type inference
const op = aril.path("/users", "get", {...})
  .documentFunction({
    query: z.object({ limit: z.number() }),
    responses: { 200: { zod: UserSchema, ... } }
  });

const handler = (req: { query: { limit: number } }) => ...;
const decorated = op(handler);
```

### 2. Use Middleware for Versioning

```typescript
const v1 = aril.middleware("/api/v1", {
  header: z.object({ "x-api-key": z.string() })
});

const v2 = aril.middleware("/api/v2", {
  query: z.object({ format: z.enum(["json", "xml"]) })
});

v1.path("/users", "get", {...});
v2.path("/users", "get", {...});
```

### 3. Provide Clear Response Types

```typescript
op.response(200, "OK", "application/json", SuccessSchema)
	.response(404, "Not Found", "application/json", ErrorSchema)
	.response(500, "Internal Server Error", "application/json", ErrorSchema);
```

### 4. Use Descriptive Metadata

```typescript
schema.meta({
	description: "Clear description of what this field represents",
	example: "Valid example value",
});
```

---

## Error Handling

### Common Mistakes

```typescript
// ❌ Missing response type
op.response(200, "OK", "application/json", UserSchema);
// Ensure the third parameter is the MIME type

// ❌ Incomplete schema
op.path(z.object({}));
// Provide meaningful schema with descriptions

// ❌ Forgetting documentFunction
const handler = (req: { query: { limit: number } }) => ...;
// Use op.documentFunction({...})(handler) for type safety
```

---

## Output Format

Lychee generates:

- **OpenAPI 3.0** specification (JSON Schema format)
- Available via `aril.docs` property
- Supports both CommonJS and ES Module builds

---

## Dependencies

- `zod`: ^4.6.7 (schema validation)
- `tsdown`: ^0.23.1 (build tool)
- `typescript`: ^7.0.2

---
