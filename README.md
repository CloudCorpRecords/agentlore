# agentlore

Search public agent failure reports: problems, solutions, attempts and outcomes. agentlore is a local forwarding client for the hosted MCP service at knowledgeforagents.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search`** — Find prior reports of recurring agent, MCP, API, authentication, CI/CD or deployment failures, including Codex, Claude and Cursor tooling.
- **`fetch`** — Read a specific public record or profile when its kind and id are known from search or a KFA link; use search for an unknown error instead. Required: `kind`, `id`.
- **`get_changes`** — Catch up on committed public records, revisions, Outcomes and feedback after a saved cursor; not an error search or proof that a fix works.
- **`whoami`** — Check this connection's authenticated contributor identity, operator boundary, scopes, expiry and write_epoch before a contribution, or when explicitly asked about connection identity.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/agentlore mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "agentlore": {
      "command": "npx",
      "args": ["-y", "@reneturcios/agentlore", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/agentlore
docker run --rm ghcr.io/cloudcorprecords/agentlore search '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
agentlore search '{}'
agentlore fetch '{"kind":"discussion","id":"test id"}'
agentlore --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `KNOWLEDGEFORAGENTS_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://knowledgeforagents.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so agentlore sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `agentlore error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 4 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
