---
name: tat-create
description: >
  Create TAT (Tiny API Test) test files for HTTP APIs and MCP servers. Default output is `.tat.yml` (YAML).
  Also supports `.tat.json`. Use when the user wants to create, scaffold, or generate a new TAT
  test file, write API or MCP tool tests, test read/write MCP tools, or asks "create a tat file", "new tat test",
  "scaffold API tests", "write tests for my API", or similar.
---

# tat-create

Generate `.tat.yml` (default) or `.tat.json` test files for the TAT CLI 2.0.0 (HTTP and MCP).

## Workflow

1. **Check prerequisites** -- run `node --version`, `npm ls @nanotiny/tiny-api-test` (or `npm ls -g @nanotiny/tiny-api-test`), and `tat --version` (or use the project's local executable). This skill targets CLI 2.0.0; Node.js 22+ is required (24 recommended). If Node.js is older than 22, ask the user to upgrade Node.js before installing or running the 2.0.0 CLI. If the CLI is missing or older than 2.0.0, tell the user:

   > Install or upgrade to the supported CLI version after checking the project's dependency policy:
   >
   > ```bash
   > npm install -g @nanotiny/tiny-api-test@2.0.0
   > ```
   >
   > Or as a dev dependency: `npm install -D @nanotiny/tiny-api-test@2.0.0`

   Wait for confirmation before installing or upgrading. For newer 2.x versions, use 2.0.0-compatible syntax; check the installed CLI's schema if newer features are needed.

2. **Gather info** -- ask the user (if not already provided):
   - HTTP API or MCP server? Inspect the existing API contract, MCP tool definitions, or server implementation if available before asking.
   - HTTP: base URL, endpoints/methods, expected status codes and body.
   - MCP: Streamable HTTP endpoint, exact tool names and input schemas, expected result shape or tool errors, and whether tools modify state. Do not invent names, arguments, or output fields.
   - Authentication scheme and variable names (do not request or embed actual secrets).
   - For write tests: confirm a safe test environment, test-owned records, and cleanup strategy.
   - Format preference? (default: `.tat.yml`; also supports `.tat.json`)

3. **Generate the file** using the templates below. Write to `<name>.tat.yml` (or `.tat.json`). A root `mcp` object selects MCP mode; omit it for HTTP. Never mix HTTP and MCP methods in one file. Use separate files in the same directory.

4. **Validate** -- run `tat validate <file>` with the supported CLI (use `npx --no-install tat validate <file>` if the CLI is installed locally). Validation does not connect to an MCP server; a warning for an intentionally runtime-supplied variable is expected. Fix validation errors before handing over the file.

5. **Run only when requested** -- validation is not execution. `tat run` sends real requests/tool calls and executes any configured setup command. Do not run against production or invoke write tools without explicit authorization for the target and data. Provide the run command and required variable names instead.

## HTTP YAML Template (default)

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

## HTTP JSON Template

```json
{
  "$schema": "https://unpkg.com/@nanotiny/tiny-api-test@2.0.0/schema.json",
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

## MCP YAML Template

Example contract: an `add` tool accepts numeric `a` and `b` and returns `structuredContent.sum`. Adapt to the actual server contract.

```yaml
mcp:
  transport: streamable-http
  url: http://127.0.0.1:3917/mcp
  headers:
    Authorization: "Bearer {{token}}"

suites:
  - name: MCP tools
    tags: [smoke]
    tests:
      - name: Discover tools
        method: tools/list
        assert:
          - "tools is not null"

      - name: Add numbers
        method: tools/call
        params:
          name: add
          arguments: { a: 2, b: 3 }
        assert:
          - "structuredContent.sum == 5"
```

- Only Streamable HTTP is supported (not stdio or legacy HTTP+SSE). Only `tools/list` and `tools/call` are supported; OAuth negotiation, prompts and resources are not.
- Each list test fetches one page. Use the returned `nextCursor` for later pages when the contract has pagination.
- Assert on the raw result, e.g. `structuredContent.sum`, `content.text`, `isError`, `$body`, `$duration`. There is no `$status` or `$headers` in MCP mode; HTTP test fields are not valid.
- Use `expectError: true` only for an expected tool result with `isError: true`, and assert on the specific error. Protocol, transport and timeout failures always fail.
- For state-changing workflows, create test-owned data, capture its returned ID, read after each write, delete it, then verify the expected not-found error. Run the whole suite in order. TaT does not retry, roll back, or guarantee cleanup after failure.
- See [MCP examples](references/mcp-examples.md) for JSON, pagination, negative tests, write-tool CRUD, and secure runtime variables.

## Schema Quick Reference

See [references/schema-reference.md](references/schema-reference.md) for full field definitions, assertion operators, and capture syntax.

## Key Rules

- **File extension**: use `.tat.yml` by default (`.tat.yaml` and `.tat.json` also work)
- **Env vars**: put non-secret values such as a base URL in `env`; reference with `{{varName}}`. Pass secrets at runtime with `--variables-stdin` (JSON), not in YAML/JSON, URLs, command arguments, or committed env files.
- **HTTP assertions**: use `$status`, `$headers.<name>`, `$duration` for response metadata; body object fields are spread at root (e.g. `name == 'Alice'` not `body.name`)
- **Array bodies**: use `$body.field` (first element) or `$body.field | $index == N`
- **Captures**: `capture: { varName: "path.to.field" }` -- saved for later tests via `{{varName}}`
- **HTTP methods**: GET, POST, PUT, PATCH, DELETE, HEAD
- **YAML strings**: quote URLs containing `{{` interpolation and assertion expressions with special chars
- **Test naming**: use descriptive names like `"GET /users returns 200"` or `"Create user with valid payload"`
- **Suite organization**: group related tests into suites; use tags for filtering

## Common Patterns

### HTTP CRUD suite

Use only a test environment and test-owned records; the token is supplied at runtime. Adapt the expected status codes to the API's contract.

```yaml
env:
  baseUrl: https://api.example.com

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
