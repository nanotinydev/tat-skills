---
name: tat-create
description: >
  Create TAT (Tiny API Test) test files for HTTP API testing. Default output is `.tat.yml` (YAML).
  Also supports `.tat.json`. Use when the user wants to create, scaffold, or generate a new TAT
  test file, write API tests for an endpoint, or asks "create a tat file", "new tat test",
  "scaffold API tests", "write tests for my API", or similar.
---

# tat-create

Generate `.tat.yml` (default) or `.tat.json` test files for the TAT CLI.

## Workflow

1. **Check prerequisite** -- run `npm ls @nanotiny/tiny-api-test` (or check for a global install with `npm ls -g @nanotiny/tiny-api-test`). If not installed, tell the user:

   > `@nanotiny/tiny-api-test` is not installed. Install it to use the `tat` CLI:
   >
   > ```bash
   > npm install -g @nanotiny/tiny-api-test
   > ```
   >
   > Or as a dev dependency: `npm install -D @nanotiny/tiny-api-test`

   Wait for confirmation before continuing.

2. **Gather info** -- ask the user (if not already provided):
   - Base URL of the API
   - Which endpoints/methods to test
   - Any auth (bearer token, basic auth, API key)?
   - Format preference? (default: `.tat.yml`; also supports `.tat.json`)

3. **Generate the file** using the templates below. Write to `<name>.tat.yml` (or `.tat.json`).

4. **Validate** -- run `tat validate <file>` to confirm schema correctness.

## YAML Template (default)

```yaml
env:
  baseUrl: https://api.example.com

suites:
  - name: Suite Name
    tags: [smoke]
    tests:
      - name: GET /endpoint returns 200
        method: GET
        url: "{{baseUrl}}/endpoint"
        assert:
          - "$status == 200"
```

## JSON Template

```json
{
  "$schema": "https://unpkg.com/@nanotiny/tiny-api-test@1.0.5/schema.json",
  "env": { "baseUrl": "https://api.example.com" },
  "suites": [
    {
      "name": "Suite Name",
      "tags": ["smoke"],
      "tests": [
        {
          "name": "GET /endpoint returns 200",
          "method": "GET",
          "url": "{{baseUrl}}/endpoint",
          "assert": ["$status == 200"]
        }
      ]
    }
  ]
}
```

## Schema Quick Reference

See [references/schema-reference.md](references/schema-reference.md) for full field definitions, assertion operators, and capture syntax.

## Key Rules

- **File extension**: use `.tat.yml` by default (`.tat.yaml` and `.tat.json` also work)
- **Env vars**: put base URL and tokens in `env`; reference with `{{varName}}`
- **Assertions**: use `$status`, `$headers.<name>`, `$duration` for response metadata; body object fields are spread at root (e.g. `name == 'Alice'` not `body.name`)
- **Array bodies**: use `$body.field` (first element) or `$body.field | $index == N`
- **Captures**: `capture: { varName: "path.to.field" }` -- saved for later tests via `{{varName}}`
- **Methods**: GET, POST, PUT, PATCH, DELETE, HEAD
- **YAML strings**: quote URLs containing `{{` interpolation and assertion expressions with special chars
- **Test naming**: use descriptive names like `"GET /users returns 200"` or `"Create user with valid payload"`
- **Suite organization**: group related tests into suites; use tags for filtering

## Common Patterns

### CRUD suite

```yaml
env:
  baseUrl: https://api.example.com
  token: your-token-here

suites:
  - name: Users CRUD
    tags: [users, crud]
    tests:
      - name: Create user
        method: POST
        url: "{{baseUrl}}/users"
        headers:
          Authorization: "Bearer {{token}}"
        body:
          name: Alice
          email: alice@example.com
        assert:
          - "$status == 201"
          - "id is not null"
          - "name == 'Alice'"
        capture:
          userId: id

      - name: Get created user
        method: GET
        url: "{{baseUrl}}/users/{{userId}}"
        headers:
          Authorization: "Bearer {{token}}"
        assert:
          - "$status == 200"
          - "name == 'Alice'"

      - name: Update user
        method: PUT
        url: "{{baseUrl}}/users/{{userId}}"
        headers:
          Authorization: "Bearer {{token}}"
        body:
          name: Bob
        assert:
          - "$status == 200"
          - "name == 'Bob'"

      - name: Delete user
        method: DELETE
        url: "{{baseUrl}}/users/{{userId}}"
        headers:
          Authorization: "Bearer {{token}}"
        assert:
          - "$status == 204"
```

### Auth with setup script

```yaml
setup: node scripts/get-token.js

suites:
  - name: Protected endpoints
    tests:
      - name: Access protected resource
        method: GET
        url: "{{baseUrl}}/protected"
        headers:
          Authorization: "Bearer {{token}}"
        assert:
          - "$status == 200"
```

### Health check (minimal)

```yaml
env:
  baseUrl: https://api.example.com

suites:
  - name: Health
    tags: [smoke]
    tests:
      - name: Health check returns 200
        method: GET
        url: "{{baseUrl}}/health"
        assert:
          - "$status == 200"
```
