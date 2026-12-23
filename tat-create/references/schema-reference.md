# TAT 2.0.0 File Schema Reference

A file without `mcp` uses HTTP mode; a file with root `mcp` uses MCP mode. The modes cannot be mixed within a file. The published schema is pinned to the scoped package at exactly 2.0.0; do not substitute an unscoped package or a floating version.

## Top-Level Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `env` | `object \| string` | No | Inline string-valued `{ key: value }` vars or path to a JSON file |
| `mcp` | `object` | MCP only | Selects MCP mode; see below |
| `setup` | `string` | No | Shell command run before tests; JSON stdout merged into env |
| `timeout` | `number` | No | Default request timeout (ms) for all tests |
| `suites` | `Suite[]` | **Yes** | Array of test suites |
| `$schema` | `string` | No | JSON Schema URL (JSON format only): `https://unpkg.com/@nanotiny/tiny-api-test@2.0.0/schema.json` |

## Suite Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `string` | **Yes** | Suite name |
| `tags` | `string[]` | No | Tags for `--tag` filtering |
| `skip` | `boolean` | No | Skip entire suite |
| `tests` | `Test[]` | **Yes** | Array of tests |

## HTTP Test Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `string` | **Yes** | Test name |
| `method` | `string` | **Yes** | `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD` |
| `url` | `string` | **Yes** | Request URL, supports `{{var}}` interpolation |
| `headers` | `object` | No | HTTP headers, supports `{{var}}` interpolation |
| `body` | `any` | No | Request body; objects auto-serialized as JSON |
| `assert` | `string[]` | No | Assertion expressions (all must pass) |
| `capture` | `object` | No | `{ varName: "queryExpr" }` -- captured for later tests |
| `response` | `true \| { status?: true, body?: true, headers?: true, header?: true }` | No | Include response in output |
| `skip` | `boolean` | No | Skip this test |
| `timeout` | `number` | No | Per-test timeout in ms |

## HTTP Response Context (available in assertions)

| Variable | Description |
|----------|-------------|
| `$status` | HTTP status code |
| `$headers` | Response headers (lowercase keys) |
| `$body` | Full response body |
| `$duration` | Request duration in ms |
| `<field>` | Body object fields spread at root (object responses only) |

For array responses, use `$body.field` (first element) or `$body.field | $index == N`.

## MCP Configuration

| Field | Required | Description |
|-------|----------|-------------|
| `mcp.url` | Yes | Streamable HTTP endpoint (`http://` or `https://`, without embedded credentials) |
| `mcp.transport` | No | `streamable-http` (the default; only supported transport) |
| `mcp.headers` | No | String-valued headers applied to every MCP request |

The URL and headers resolve once before connecting, using environment, setup or runtime variables, never captures. Missing variables are configuration errors (exit code 2).

## MCP Test Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Test name |
| `method` | Yes | `tools/list` or `tools/call` |
| `params` | For calls | For `tools/list`: optional `cursor` string. For `tools/call`: required non-empty `name` and optional `arguments` object. Interpolation includes prior captures. |
| `expectError` | No | Calls only; expects a result with `isError: true` and still evaluates assertions |
| `assert`, `capture`, `skip`, `timeout` | No | Same meaning as HTTP; default MCP timeout 30000 ms |
| `response` | No | `true` or `{ body: true }` only; includes raw MCP result |

Do not use HTTP fields (`url`, `headers`, `body` at test level), HTTP methods, or HTTP response status/header selectors in MCP tests. Unknown keys fail validation (except `x-` extensions defined by the schema).

## MCP Response Context

| Field | Description |
|-------|-------------|
| `$body` | Entire raw MCP result |
| `$duration` | Operation time in milliseconds |
| `tools`, `nextCursor` | Result of `tools/list`; one page per test |
| `structuredContent`, `content`, `isError` | Result fields of `tools/call` when returned by server |

There is no `$status` or `$headers`. JSON text within `content.text` is a string, not parsed into fields; assert with string operators if no structured result exists.

Expected tool errors must use `expectError: true` and preferably a specific error assertion. A normal result fails when an error is expected; protocol/transport errors and timeouts always fail. Without `expectError`, any result with `isError: true` fails even with no assertions.

## Assertion Operators (both modes)

| Operator | Example |
|----------|---------|
| `==` / `!=` | `name == 'Alice'` |
| `>` `<` `>=` `<=` | `age >= 18` |
| `is null` / `is not null` | `id is not null` |
| `contains` | `bio contains 'engineer'` |
| `startswith` / `endswith` | `email endswith '.com'` |
| `like` | `name like 'Ali*'` |
| `in` / `not in` | `role in 'admin,user'` |
| `between X and Y` | `age between 18 and 65` |
| `&&` / `\|\|` | `status == 'ok' && code == 0` |

## Capture Syntax

Uses `@nanotiny/json-expression` `query()`:

| Pattern | Description |
|---------|-------------|
| `field` | Direct field from body |
| `parent.child` | Nested field |
| `array.field` | Field from first array element |
| `array.field \| $index == N` | Field at index N (zero-based) |
| `array.field \| filterField == 'val'` | Field from matching element |

For nested arrays, qualify the filter with the array name, e.g. `structuredContent.orders.id | orders.status == 'pending'`. An unqualified filter on this nested path can silently select the first item. A path through an array returns the first match, not an all-elements assertion.

## Variable Interpolation

Use `{{varName}}` in HTTP `url`, `headers`, and `body`; MCP `mcp.url`, `mcp.headers`, and operation `params`. Sources include:

- `env` object or JSON file
- `setup` / `--env-cmd` stdout (JSON)
- runtime `--variables key=value` for non-secrets or `--variables-stdin` (JSON object of string values) for secrets
- `capture` from previous tests (accumulates across suites; cannot change MCP endpoint/headers)

Keep actual credentials out of generated files, process arguments, captures and response output. Do not enable response output if results contain secrets.

## MCP Execution

One MCP session per file run, initialized only when a test runs, reused across suites, and closed at the end. Validation does not connect. No automatic retries, rollback or teardown. A write that times out may have succeeded; cleanup can be skipped by `--bail` or interrupted runs. See [MCP examples](mcp-examples.md) for safe stateful testing.

See the [TaT CLI documentation](https://github.com/nanotinydev/tat/blob/main/tat-cli/README.md#testing-mcp-servers) for more details.
