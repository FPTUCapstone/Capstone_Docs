# TripMate API Response Standard

Status: **APPROVED - 2026-09-12**

Scope: Backend, Frontend, and Mobile API integration

# Decision

TripMate APIs return typed DTOs directly for successful responses. They do not wrap successful or
failed responses in a synthetic `{ success, statusCode, message, data, errors }` envelope.

Failures follow RFC 7807:

- request-validation failures return `ValidationProblemDetails` with field-level `errors`;
- business failures return `ProblemDetails` with the stable `errorCode` extension;
- conflict responses may add a documented typed extension such as `existingPoiId`;
- unexpected failures return generic non-sensitive `ProblemDetails` without exception, stack,
  SQL, credential, or infrastructure details;
- authentication challenges may return no body when that is the actual JwtBearer runtime behavior,
  and OpenAPI must not advertise a body the runtime does not return.

# Success Examples

A single-resource endpoint returns its typed DTO directly:

```json
{
  "id": 42,
  "name": "My Khe Beach"
}
```

A paginated endpoint returns its typed page DTO directly:

```json
{
  "page": 1,
  "pageSize": 20,
  "totalCount": 1,
  "totalPages": 1,
  "items": []
}
```

A cursor-paginated endpoint (feeds, chat history, notification inboxes) returns its typed cursor page DTO directly using `Take(limit + 1)` lookahead:

```json
{
  "items": [],
  "nextBeforeId": 1042,
  "hasMore": true
}
```

# Pagination Standards

All new paginated `api/v1/*` endpoints MUST follow these rules (existing v1 endpoints retain their documented contracts unless versioned or updated additively):

## 1. Choosing Offset vs. Cursor / Keyset Pagination

- **Offset Pagination** (`page`, `pageSize`): use for administrative/operator/provider management tables and multi-filter discovery screens where jumping to an arbitrary page or displaying `totalCount` is required.
- **Cursor / Keyset Pagination** (`beforeId` or `before<Entity>Id`, `limit`): use for chronological feeds, chat histories, notification inboxes, and infinite-scroll mobile lists where deep offset scanning degrades performance or live inserts shift pages.

## 2. Standard Parameters, Bounds & Overflow Safety

- **Defaults & Bounds**: `DefaultPage = 1`, `DefaultPageSize = 20`, `MaxPageSize = 100` (defined canonically in `PaginationPolicy`).
- **Validation on New Endpoints**: invalid pagination parameters (`page < 1`, `pageSize < 1`, `pageSize > MaxPageSize`, `limit < 1`, `limit > MaxPageSize`, or non-positive cursors) MUST return `400 ValidationProblemDetails` with field-level `errors`.
- **Overflow-Safe Offset**: compute offsets in 64-bit arithmetic (`((long)page - 1) * pageSize`). When the computed offset overflows `int.MaxValue` or satisfies `offset >= totalCount`, short-circuit and return an empty page with the accurate `totalCount` and `totalPages` without executing `OFFSET ... FETCH` or detail hydration queries.
- **Cursor Lookahead**: fetch `limit + 1` rows ordered by key descending; `hasMore = rows.Count > limit`, trim to `limit`, and set `nextBeforeId` (or entity-specific cursor field) to the last returned item's key when `hasMore` is `true`, else `null`.

## 3. Deterministic Ordering, Query Hygiene & Database Indexing

- **Deterministic Tie-Breaker**: every paginated `ORDER BY` on a non-unique column (e.g., `updated_at`, `created_at`, `due_date`, `run_date`, `submitted_at`) MUST include a unique tie-breaker (`.ThenBy(x => x.Id)` or `.ThenByDescending(x => x.Id)`) so records never duplicate or disappear across page boundaries.
- **No In-Memory Full-Table Pagination**: `Skip`/`Take` (or keyset `WHERE id < @beforeId`) MUST execute in SQL before entity materialization. When merging multiple tables (e.g., moderation queues or trip history), merge lightweight keys first and hydrate only the winning `<= pageSize` rows.
- **Avoid Cartesian Explosion**: paginated queries with multiple one-to-many `.Include()` calls MUST use `.AsSplitQuery()` or batch-hydrate child collections by the current page's IDs.
- **Pure Reads**: use `.AsNoTracking()` on pure read-only paginated queries (never on tracked command mutations).
- **Composite Index Alignment**: every paginated query on a growing table MUST be backed by a SQL Server composite index matching its leading filter and `ORDER BY` key order (managed via idempotent Database-First SQL migration scripts).
- **Non-Breaking Evolution**: when adding server-side pagination to an existing bare-array endpoint consumed by Web or Mobile, introduce an additive `/paged` route or additive nullable response fields rather than breaking existing array consumers.

# Error Examples

Validation failure:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "page": [
      "Page must be greater than zero."
    ]
  }
}
```

Business failure:

```json
{
  "status": 404,
  "title": "The requested resource was not found.",
  "errorCode": "Poi.NotFound"
}
```

# Contract Rules

- JSON property names use `camelCase`.
- HTTP status codes, request fields, response fields, nullability, defaults, enums, and error
  extensions must match the approved API contract and generated OpenAPI document.
- Stable `errorCode` values are integration contracts; FE and Mobile must not depend on mutable
  English message text.
- Nullable properties that belong to a DTO remain present and may contain `null`, unless a specific
  endpoint contract explicitly states otherwise.
- BE, FE, and Mobile must update the canonical API contract before introducing an incompatible
  response shape.

# Reconciliation Note

The Engineering Quality Checklist and Team Engineering Rules previously included a unified-envelope
example. D4 for TM-58 explicitly resolves that conflict in favor of the established Backend
`Result<T>` plus RFC 7807 pipeline, which is also used by TM-98. This file is the canonical TripMate
API response decision for subsequent integration work.
