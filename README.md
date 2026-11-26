# rulefolio

Why did the validator reject that invoice — and what does the rule actually require? rulefolio is a local forwarding client for the hosted eInvoiceGoblin counterfoil MCP service: it answers `tools/list` locally from the captured tool definitions and forwards every call to the service, returning the answers exactly as the service sends them back.

The four tools read the vendor's stored register of EU e-invoice business rules. Three of them only look things up in that register; the fourth reads an invoice XML slice you supply. Nothing here validates an invoice with Schematron, declares an invoice passed, stores your XML, or screens a named person or entity — the register is a published dataset, and the invoice is your own document checked against it.

## The tools

- **`get_rule`** — Read one stored rule by `id` (such as `BR-01` or `BR-IC-05`): the stored statement, context, test, plain reading, fix and source URL. `id` is required.
- **`search_rules`** — Find stored rules by `query` words, a business-term `bt` code such as `BT-24`, or a stored `group` such as `payment`, `totals` or `reverse-charge`. Every argument is optional; at most 100 hits come back, each with the statement, plain reading, fix and source URL.
- **`explain_error`** — Paste a rule id or a validator message that quotes one in `text`, and get back the matching stored rule: statement, plain reading, fix and source URL. `text` is required.
- **`check_invoice`** — Send a UBL Invoice XML slice (at most 60,000 characters) in `xml` and get back the business terms the slice writes, the field-map gaps, and a stored note when BR-DE-15 finds no non-empty buyer reference (BT-10). No Schematron runs, the result never says the invoice passed, and the XML is not stored. `xml` is required.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/rulefolio mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "rulefolio": {
      "command": "npx",
      "args": ["-y", "@reneturcios/rulefolio", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/rulefolio
docker run --rm ghcr.io/cloudcorprecords/rulefolio get_rule '{"id":"BR-01"}'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
rulefolio get_rule '{"id":"BR-01"}'
rulefolio search_rules '{"group":"payment"}'
rulefolio explain_error '{"text":"BR-01 validation failed"}'
rulefolio check_invoice '{"xml":"<Invoice><ID>1</ID></Invoice>"}'
rulefolio --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `RULEFOLIO_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://einvoicegoblin.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers, so no authentication header is ever sent; the tool surface was captured keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `rulefolio error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured surface (the 4 tools, deep-equal, titles included exactly as captured, and each `required` list exactly as captured — `search_rules` carries none), exercises the session handshake and its reuse, verifies that no `Authorization` or `X-API-Key` header is ever sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
