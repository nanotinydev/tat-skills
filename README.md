# TAT Skills

The TAT skills are designed to help coding agents create and work with Tiny API Test (TAT) files for HTTP API and MCP server testing. These skills provide practical guidance for generating `.tat.yml` and `.tat.json` test files, organizing API test suites, and following the expected TAT schema and conventions.

## Available Skills

- **`tat-create`**: Creates new TAT test files for HTTP API and MCP server testing. Useful for scaffolding `.tat.yml` or `.tat.json` files, generating HTTP endpoint and MCP tool tests (including read/write workflows), setting up authentication headers, and validating test definitions for the TAT CLI.

## Compatibility

`tat-create` targets [Tiny API Test CLI 2.0.0](https://www.npmjs.com/package/@nanotiny/tiny-api-test/v/2.0.0), requiring Node.js 22+ (24 recommended). It supports HTTP and MCP Streamable HTTP in separate test files. See [MCP examples](tat-create/references/mcp-examples.md) for discovery, calls, expected errors, and a complete CRUD workflow. JSON templates pin the scoped schema to exactly 2.0.0.

## Feedback & Issues

If you encounter a bug, have feedback, or want to suggest an improvement to the skills, please open an issue in this repository with enough detail to reproduce the problem or describe the requested change clearly.
