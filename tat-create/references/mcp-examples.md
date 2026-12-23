# MCP Examples (TaT 2.0.0)

These examples use the actual local demo contract in [TaT's MCP examples](https://github.com/nanotinydev/tat/tree/main/examples/mcp). Start the demo server using its README, or adapt the endpoint, auth, names, input and output fields to your own server. The demo's token is `local-demo-token` (not a real credential). Do not copy these tool names into unrelated servers without checking their definitions.

## Discovery, paging, read-only calls and expected errors (YAML)

`tools/list` fetches one page; the second test depends on the first capturing a non-null cursor. Only write that test if the server contract has another page. Tool order should only be asserted when guaranteed by the contract.

```yaml
# MCP test file: the root `mcp` object makes every test talk to that MCP server.
# `token` is deliberately not defined here. Supply it at run time (see README.md).
env:
  baseUrl: http://127.0.0.1:3917
  person: Ada

mcp:
  transport: streamable-http
  url: "{{baseUrl}}/mcp"
  headers:
    Authorization: "Bearer {{token}}"

timeout: 5000

suites:
  - name: Discovery
    tags: [smoke]
    tests:
      - name: First page of tools
        method: tools/list
        assert:
          - "tools.name == 'greet'" # a path through an array gives the first item
          - "nextCursor is not null"
        capture:
          cursor: nextCursor
          addDescription: "tools.description | name == 'add'" # pick an item with a filter

      - name: Second page of tools
        method: tools/list
        params:
          cursor: "{{cursor}}"
        assert:
          - "tools.name == 'list_orders'"
          - "nextCursor is null"

  - name: Calls
    tests:
      - name: Greets a person
        method: tools/call
        params:
          name: greet
          arguments:
            name: "{{person}}"
        assert:
          - "structuredContent.greeting startswith 'Hello, '"
          - "$duration < 5000"
        response: true # include the MCP result in the output

      - name: Adds numbers
        method: tools/call
        params:
          name: add
          arguments: { a: 2, b: 3 }
        assert:
          - "structuredContent.sum == 5"

      - name: Rejects a missing name
        method: tools/call
        expectError: true # a tool error is the expected outcome here
        params:
          name: greet
          arguments: {}
        assert:
          - "content.text contains 'required'"
```

## Nested captures and tool errors (JSON)

Use the exact pinned scoped schema URL. The nested filter must qualify `orders.status`; the subsequent test uses the captured ID. This particular demo has a known pending order with ID A-200.

```json
{
  "$schema": "https://unpkg.com/@nanotiny/tiny-api-test@2.0.0/schema.json",
  "env": {
    "baseUrl": "http://127.0.0.1:3917"
  },
  "mcp": {
    "url": "{{baseUrl}}/mcp",
    "headers": {
      "Authorization": "Bearer {{token}}"
    }
  },
  "timeout": 5000,
  "suites": [
    {
      "name": "Orders",
      "tags": ["orders"],
      "tests": [
        {
          "name": "Find the pending order",
          "method": "tools/call",
          "params": { "name": "list_orders" },
          "assert": ["structuredContent.orders is not null"],
          "capture": {
            "orderId": "structuredContent.orders.id | orders.status == 'pending'"
          }
        },
        {
          "name": "Read that order",
          "method": "tools/call",
          "params": {
            "name": "get_order",
            "arguments": { "id": "{{orderId}}" }
          },
          "assert": [
            "structuredContent.order.id == 'A-200'",
            "structuredContent.order.total == 7"
          ],
          "response": { "body": true }
        },
        {
          "name": "Unknown order is a tool error",
          "method": "tools/call",
          "expectError": true,
          "params": {
            "name": "get_order",
            "arguments": { "id": "missing" }
          },
          "assert": ["isError == true", "content.text == 'order not found'"]
        }
      ]
    }
  ]
}
```

## Write tools: full CRUD lifecycle (YAML)

This suite changes real server state. Only run against a disposable test environment with permission. The demo uses in-memory task records; a real implementation needs test-owned data and a cleanup plan. Capture the generated ID rather than hardcoding an existing record; read the record back after writes to distinguish stored changes from echoed inputs.

```yaml
# A stateful read/write workflow. The tests run in order and share one task: each step uses the ID
# that the first step captured. `tat` neither retries nor undoes a write, so the file deletes what
# it created. Run a file like this only against a test environment.
env:
  baseUrl: http://127.0.0.1:3917

mcp:
  url: "{{baseUrl}}/mcp"
  headers:
    Authorization: "Bearer {{token}}"

timeout: 5000

suites:
  - name: Task lifecycle
    tags: [write]
    tests:
      - name: Create a task
        method: tools/call
        params:
          name: create_task
          arguments: { title: Write the docs }
        assert:
          - "structuredContent.task.id startswith 'task-'"
          - "structuredContent.task.status == 'open'"
        capture:
          taskId: structuredContent.task.id

      - name: Read the created task
        method: tools/call
        params:
          name: get_task
          arguments: { id: "{{taskId}}" }
        assert:
          - "structuredContent.task.title == 'Write the docs'"
          - "structuredContent.task.status == 'open'"
        response: true

      - name: Update its status
        method: tools/call
        params:
          name: update_task
          arguments: { id: "{{taskId}}", status: done }
        assert:
          - "structuredContent.task.status == 'done'"

      - name: Read the updated task # proves the change was stored, not just echoed back
        method: tools/call
        params:
          name: get_task
          arguments: { id: "{{taskId}}" }
        assert:
          - "structuredContent.task.title == 'Write the docs'"
          - "structuredContent.task.status == 'done'"
        response: true

      - name: Delete the task
        method: tools/call
        params:
          name: delete_task
          arguments: { id: "{{taskId}}" }
        assert:
          - "structuredContent.deleted == true"

      - name: Deleted task is not found
        method: tools/call
        expectError: true
        params:
          name: get_task
          arguments: { id: "{{taskId}}" }
        assert:
          - "content.text == 'task not found'" # the right error, not just any error
```

Run the whole file or suite, not just the dependent steps. TaT never retries or rolls back writes. The delete can be skipped on `--bail` or interruption, and a timed-out create may have succeeded. Be prepared to identify and remove test-owned leftovers separately; never blindly retry a write or delete unrelated records.

## Validate and run

First validate the file (no connection is made):

```bash
tat validate tasks.tat.yml
```

Supply the token via a trusted environment variable and pipe JSON into TaT. Do not place real tokens in the command itself, the YAML, captures, or response output. Run only after verifying the target is a safe test environment and execution is authorized.

Bash (export `MCP_TOKEN` beforehand):

```bash
node -p 'JSON.stringify({ token: process.env.MCP_TOKEN })' | tat run tasks.tat.yml --variables-stdin
```

PowerShell:

```powershell
@{ token = $env:MCP_TOKEN } | ConvertTo-Json -Compress | tat run tasks.tat.yml --variables-stdin
```

For the local demo only, set the environment variable to its non-secret demo value. In CI, use the runner's secret environment injection. Use the local CLI executable instead of `tat` if it is installed in the project. Exit codes: 0 passed, 1 test failure, 2 configuration error. Report validation separately from execution; do not claim tool behavior is verified by schema validation.
