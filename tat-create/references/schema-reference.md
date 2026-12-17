# TAT File Schema Reference

## Top-Level Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `env` | `object \| string` | No | Inline `{ key: value }` vars or path to a JSON file |
| `setup` | `string` | No | Shell command run before tests; JSON stdout merged into env |
| `timeout` | `number` | No | Default request timeout (ms) for all tests |
| `suites` | `Suite[]` | **Yes** | Array of test suites |
| `$schema` | `string` | No | JSON Schema URL (JSON format only): `https://unpkg.com/@nanotiny/tiny-api-test@1.0.5/schema.json` |

## Suite Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `string` | **Yes** | Suite name |
| `tags` | `string[]` | No | Tags for `--tag` filtering |
| `skip` | `boolean` | No | Skip entire suite |
| `tests` | `Test[]` | **Yes** | Array of tests |

## Test Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `string` | **Yes** | Test name |
| `method` | `string` | **Yes** | `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD` |
| `url` | `string` | **Yes** | Request URL, supports `{{var}}` interpolation |
| `headers` | `object` | No | HTTP headers, supports `{{var}}` interpolation |
| `body` | `any` | No | Request body; objects auto-serialized as JSON |
| `assert` | `string[]` | No | Assertion expressions (all must pass) |
| `capture` | `object` | No | `{ varName: "queryExpr" }` -- captured for later tests |
| `response` | `true \| { body?: true, header?: true }` | No | Include response in output |
| `skip` | `boolean` | No | Skip this test |
| `timeout` | `number` | No | Per-test timeout in ms |

## Response Context (available in assertions)

| Variable | Description |
|----------|-------------|
| `$status` | HTTP status code |
| `$headers` | Response headers (lowercase keys) |
| `$body` | Full response body |
| `$duration` | Request duration in ms |
| `<field>` | Body object fields spread at root (object responses only) |

For array responses, use `$body.field` (first element) or `$body.field | $index == N`.

## Assertion Operators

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

## Variable Interpolation

Use `{{varName}}` in `url`, `headers`, and `body`. Sources:
1. `env` object or file
2. `setup` / `--env-cmd` stdout (JSON)
3. `capture` from previous tests (accumulates across suites)
