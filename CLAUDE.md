# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**mcp-emtrafesa** is a Model Context Protocol (MCP) server that provides AI assistants access to Peru's Emtrafesa bus transportation system. The server scrapes the Emtrafesa website to expose data about terminals, schedules, tickets, and FAQs through standardized MCP tools.

## Development Commands

```bash
# Build the project (generates JS + TypeScript declarations)
bun run build

# Format code with Bun's native formatter (config in bunfig.toml)
bun run format

# Check formatting without writing
bun run format:check

# Run with MCP Inspector for debugging
bun run inspect

# Run the Cloudflare Worker entry locally (http://localhost:8787/mcp)
bun run dev:worker

# Deploy the Worker (needs `wrangler login` or CLOUDFLARE_API_TOKEN)
bun run deploy
```

## Architecture

This project follows **Clean Architecture** principles with a clear separation between domain, infrastructure, and presentation layers:

```
src/
├── domain/
│   ├── models/emtrafesa.model.ts      # Domain schemas (domain language) + inferred types
│   └── ports/emtrafesa.repository.ts  # Repository interface (contract)
├── infrastructure/
│   ├── http/
│   │   ├── emtrafesa-http.repository.ts   # Repository only: one method per operation
│   │   ├── emtrafesa.wire.ts              # Vendor schemas + mappers to the domain
│   │   ├── http-client.ts                 # request(): transport, timeout, status errors
│   │   ├── peru-date.ts                   # todayInPeru()
│   │   ├── ticket-html.parser.ts          # Cheerio scraping of the ticket lookup page
│   │   └── ticket-pdf.ts                  # readTicketPdf(): magic-byte check + upstream error
│   └── mcp/
│       ├── server.ts                  # serveStdio entry + server factory
│       ├── instructions.ts            # Server-level instructions
│       └── tools/
│           ├── index.ts               # Tool registry
│           ├── registrar.ts           # ToolRegistrar type
│           ├── annotations.ts         # Shared READ_ONLY annotations
│           ├── error.ts               # Shared errorResponse()
│           └── <domain>/<tool-name>.ts  # One file per tool
├── config/api.ts                      # Base URL, endpoints, timeout, headers
├── index.ts                           # stdio entry point (npm binary)
└── worker.ts                          # fetch entry point (Cloudflare Workers)
```

### Key Architectural Pattern

1. **Domain Layer** (`src/domain/`): Defines the business contract via the `EmtrafesaRepository` interface. This interface defines all operations (getTerminals, getDepartureSchedules, etc.) without implementation details.

2. **Infrastructure Layer** (`src/infrastructure/`): Implements the domain interface. `EmtrafesaHttpRepository` holds _only_ the repository — one method per port operation. Transport, timezone formatting, wire mapping, HTML scraping, and PDF validation each live in their own module beside it; the repository composes them.

3. **MCP Layer** (`src/infrastructure/mcp/`): Registers MCP tools that delegate to the repository. Each tool is one self-contained file holding its strings, schemas, and registrar; response validation happens in the repository, against the schemas in `emtrafesa.model.ts`.

### Repository Interface

The `EmtrafesaRepository` interface (in `src/domain/ports/emtrafesa.repository.ts`) defines these core operations:

- `getTerminals()` - Get all bus terminals in Peru
- `getFrequentlyAskedQuestions()` - Get FAQs
- `getDestinations({ departureTerminalId })` - Get destinations reachable from an origin
- `getDepartureSchedules({ departureTerminalId, arrivalTerminalId, date? })` - Get schedules between terminals
- `getSeatAvailability({ scheduleId, departureTerminalId, arrivalTerminalId })` - Which seats are free on one departure
- `getPurchasedTickets({ DNI, email })` - Look up purchased tickets
- `getTicketPdf({ ticketCode })` - Fetch the ticket PDF as a Buffer

### SDK version and transport

The project targets **MCP TypeScript SDK v2** (`@modelcontextprotocol/server`; `@modelcontextprotocol/client` is a dev dependency used only by the E2E test). The single `@modelcontextprotocol/sdk` v1 package is no longer used.

The stdio entry point is `serveStdio(factory)` from `@modelcontextprotocol/server/stdio`, **not** `server.connect(new StdioServerTransport())`. `serveStdio` builds one server instance per connection and lets the opening exchange pick the protocol era, so the same factory serves both the 2025-era protocol and the per-request 2026-07-28 revision. The default `legacy: "serve"` must stay — every shipping host is still 2025-era.

### Two entries, one factory

`createServer(pkg, repo)` in `src/infrastructure/mcp/server.ts` is the `McpServerFactory` both entries hand to the SDK, so neither can drift from the other:

- `src/index.ts` — `startServer` → `serveStdio(factory)`. This is what `bin` publishes to npm.
- `src/worker.ts` — `createMcpHandler(factory, { legacy: "stateless" })`, whose `.fetch(request)` is the Worker's. `/mcp` takes every method (the handler answers legacy GET/DELETE with 405, correct for a sessionless server), `OPTIONS` gets the CORS preflight, `GET /` reports `{ name, version, endpoint }`, everything else 404s. CORS is `*` with no credentials — the server is read-only over public data.

Under `legacy: "stateless"` the 2025-era answer comes back as **SSE** (`text/event-stream`), one `data:` frame per message, not a JSON body. `tests/infrastructure/worker.test.ts` parses that frame; anything hand-testing the endpoint with `curl` has to as well.

Three things make the Workers runtime work, none of them optional:

- **`nodejs_compat`** in `wrangler.jsonc` supplies the global `Buffer` that `ticket-pdf.ts`, `EmtrafesaRepository.getTicketPdf` and `get-ticket-pdf` rely on. Without the flag the PDF tool is the only thing that breaks, and only at call time.
- **`cheerio/slim`** in `ticket-html.parser.ts`, not `cheerio`. The main entry pulls in `undici` (for `fromURL`) and `parse5-parser-stream`, which reach for `net`/`tls`. Slim is the same `load` over htmlparser2. The `PostConsulta.html` fixture tests cover the parser swap.
- **The `workerd` export condition** on `@modelcontextprotocol/server/_shims` swaps Ajv (which needs `eval`, forbidden in Workers) for `CfWorkerJsonSchemaValidator`. Wrangler sets that condition itself — nothing to configure, but don't bundle the Worker with a tool that ignores export conditions.

`bun test` exercises `worker.ts` under Bun, so it proves the wiring, not runtime compatibility. Only `wrangler dev` (workerd) proves that.

### workerd does not trust Emtrafesa's TLS root

`www.emtrafesa.pe` serves a Sectigo cert rooted at **Sectigo Public Server Authentication Root R46**, which is missing from workerd's compiled-in CA set. Every request from `wrangler dev` fails as `Error: internal error; reference = …` — a TLS verification failure wearing a generic message, indistinguishable from a network problem. Node, Bun and curl all reach the same host fine, so the failure only ever shows up in the Worker.

`certs/sectigo-r46.pem` is that root, extracted from the chain the server sends, and `dev:worker` points `NODE_EXTRA_CA_CERTS` at it. Refresh it with:

```bash
echo | openssl s_client -connect www.emtrafesa.pe:443 -servername www.emtrafesa.pe -showcerts 2>/dev/null \
  | awk '/BEGIN CERT/{c++} c==3' > certs/sectigo-r46.pem
```

The file is local-dev scaffolding only — it is npm-ignored and never reaches a deployed Worker. It does not need to: Cloudflare's edge has its own trust store and **does** trust R46, verified against the deployed `https://mcp-emtrafesa.georgegiosue.dev/mcp` with every tool. The gap is workerd's alone.

## MCP Tool Registration

Each tool exports a `register` function typed as `ToolRegistrar` and is listed in the `tools` array in `src/infrastructure/mcp/tools/index.ts`. Tools call `server.registerTool()` directly — it already infers the handler's params from the `inputSchema` it is handed, so no wrapper is needed.

```typescript
export const register: ToolRegistrar = (server, repository) => {
  server.registerTool(
    "tool-name",
    {
      title: "Tool Name",
      description: DESCRIPTION,
      inputSchema,
      outputSchema,
      annotations: READ_ONLY,
    },
    async (params) => {
      try {
        const output = { key: await repository.someMethod(params) };

        return {
          content: [{ type: "text", text: JSON.stringify(output) }],
          structuredContent: output,
        };
      } catch (error) {
        return errorResponse(error);
      }
    },
  );
};
```

Schemas must be `z.object(...)`, not raw shapes — v2 wants Standard Schema. `READ_ONLY` lives in `tools/annotations.ts`; `get-departure-schedules` spreads it and overrides `idempotentHint: false`. That every tool advertises a title, annotations, and an output schema is enforced by the E2E tests in `tests/infrastructure/build.test.ts`, not by the type system.

### Output schemas are object-rooted on purpose

Every `outputSchema` wraps its array in a named key (`terminals`, `arrivalTerminals`, `schedules`, `faqs`, `tickets`). The SDK wraps an _array-rooted_ `outputSchema` in a `{ result: … }` envelope for 2025-era clients and leaves it bare for 2026-era ones; naming the key ourselves keeps one payload shape on every era. `get-ticket-pdf` has no `outputSchema` — it returns an embedded resource.

### Tool results

Data tools build one `output` local and return it twice, which is the SDK's documented shape:

```typescript
const output = { terminals: await repository.getTerminals() };

return {
  content: [{ type: "text", text: JSON.stringify(output) }],
  structuredContent: output,
};
```

The text block must stay parseable JSON — it is the same payload for clients that do not read `structuredContent`. Do not prefix, fence, or annotate it. The single `output` local is what keeps the two renderings from drifting; `structuredContent` is validated against `outputSchema` at runtime, the text block is not.

`get-ticket-pdf` is the exception: it returns an embedded resource, not JSON.

### Special Handling: PDF Downloads

The `get-ticket-pdf` tool returns an MCP resource with base64-encoded PDF data, not plain text: a `resource` content block whose `blob` is `pdf.toString("base64")`.

### Date Formatting

When no date is provided for schedules, the system defaults to Peruvian locale formatting (`es-PE`, `America/Lima`) in DD/MM/YYYY format.

### Error Handling

All tools use a shared `errorResponse()` helper that returns `{ isError: true, content: [{ type: "text", text: error.message }] }`.

The HTTP repository throws on every non-2xx response, on timeout (15s, from `config/api.ts`), and on a response whose shape fails its Zod schema — so a failure reaches the model as a readable message instead of a JSON parse error or silently wrong data.

## Adding New Tools

To add a new MCP tool:

1. Add a response schema (and its inferred type) to `src/domain/models/emtrafesa.model.ts`
2. Add the method signature to `EmtrafesaRepository` in `src/domain/ports/emtrafesa.repository.ts`
3. Implement it in `EmtrafesaHttpRepository`, going through `request()` from `http-client.ts` so it inherits status checking and the timeout. Keep decoding logic (scraping, binary formats) in its own `*.parser.ts` module — the repository file stays orchestration only
4. Create `src/infrastructure/mcp/tools/<domain>/<tool-name>.ts` exporting a `register: ToolRegistrar`
5. Add it to the `tools` array in `src/infrastructure/mcp/tools/index.ts`

## Web Scraping Notes

- Some endpoints return JSON directly (`GetSucursales`, `GetPreguntasFrecuentes`)
- The ticket lookup endpoint (`PostConsulta`) returns HTML that is parsed with Cheerio
- The `User-Agent` header is set to "mcp-emtrafesa" for all requests
- All requests go through `https://www.emtrafesa.pe` (both the apex and `www` hosts serve the same endpoints)
- The ticket-download key is `<tipo>,<serie>,<codigo>` — the commas stay literal, only the caller-supplied code is percent-encoded
- `ComprobanteDescarga` answers an unknown ticket code with **HTTP 200 and `Content-Type: application/pdf`**, but a .NET error object as the body. Neither the status nor the content type catches it, so `readTicketPdf` checks the `%PDF` magic bytes and relays the upstream `message`
- The E2E PDF fixture in `tests/e2e/fixtures-preload.mjs` must build its `ArrayBuffer` with `TextEncoder`, not `Buffer.from(x).buffer` — Buffer allocations come from a shared pool, so `.buffer` is the whole pool rather than those bytes and the `%PDF` check would not see them

## Code style

No comments in source files. Names and structure carry the intent; anything that genuinely needs explaining (upstream quirks, protocol-era behavior) is documented here instead.

## Releases

`.github/workflows/release.yml` runs release-please on every push to `master`. It keeps a release PR open with the next version and `CHANGELOG.md`, derived from the commit types: `fix:` is a patch, `feat:` a minor, `!` or `BREAKING CHANGE` a major; other types release nothing on their own. Merging that PR creates the tag and the GitHub release and publishes to npm. Do not bump the version or run `npm publish` by hand.

Publishing uses npm trusted publishing (OIDC), so there is no npm token. npm matches the workflow by filename: renaming `release.yml` breaks it until the trusted publisher on npmjs.com is updated.

## Server name and version

`src/index.ts` imports `name` and `version` straight from `package.json`. `bun build` inlines them into the bundle and tree-shakes the rest of the manifest away, so there is no runtime filesystem lookup. This requires `resolveJsonModule` plus `package.json` in the `include` list of both tsconfigs (`composite: true` demands every file be listed).

## The domain speaks domain language, not Emtrafesa's

`src/domain/models/emtrafesa.model.ts` defines `Terminal { id, name, address }`, `FAQ { question, answer }`, and `Schedule { departsAt, availableSeats, priceFirstDeck, … }`. Emtrafesa's own shapes — `Id` / `Nombre` / `Direccion`, `Programacion_Id`, `Precio_Piso1`, `ArrIncremento` — exist **only** in `src/infrastructure/http/emtrafesa.wire.ts`, which parses them and maps them across. Nothing outside that one file may name a vendor field. If Emtrafesa renames a column, the fix is confined to the mapper.

These domain schemas are also the tools' `outputSchema`, so they are the public MCP contract.

Two translations worth knowing:

- **Dates.** The wire sends `Embarque_FechaHora: "/Date(1774224000000)/"` — a genuine UTC epoch (verified: it renders to 19:00 in `America/Lima`, matching the `_Str` field). The mapper converts it to ISO 8601 as `departsAt` / `arrivesAt` and keeps the local clock strings as `departureTime` / `arrivalTime`. A value that is not `/Date(ms)/` throws rather than silently producing `Invalid Date`.
- **`ArrIncremento` is a global table, not trip data.** It lists surcharged seats across _every_ bus layout Emtrafesa runs (17 of them), regardless of which bus serves the trip. Relayed verbatim it was 93% of the response. The mapper filters it to the schedule's own `Bus_Croquis_Id` and drops the now-redundant layout id, taking a one-schedule response from 6665 to 554 bytes.

`EsDirecto_Str` ("Directo"/"Escalas") is deliberately dropped — it is a Spanish rendering of the `isDirect` boolean, so it carries no information the domain lacks.

## Tools take city names, not ids

`get-departure-schedules` and `get-arrival-terminals` accept `from` / `to` as the city names a traveller would say. `TerminalDirectory` (`src/domain/services/terminal-directory.ts`) resolves them via `resolve(cityName)`: exact match on the normalised name (uppercased, accents stripped, whitespace collapsed), then a unique substring match, and it throws with the list of valid names when nothing or too much matches. Those messages reach the model through `errorResponse`, so it can correct itself without a round trip to the user.

The MCP surface therefore has no ids in its **inputs**. Terminal ids still exist in the output and in `EmtrafesaRepository`, because the upstream endpoints are keyed by them — the tools do the resolution so the model never has to.

Two upstream quirks the directory hides: Emtrafesa numbers destinations relative to the chosen origin (`TRUJILLO` is `001` globally but `1` as a destination), and only a subset of terminals is reachable from any given origin, so the destination list has to come from `GetSucursalesDestino`, not the global list.

`TerminalDirectory` is a class because its terminal list genuinely varies per use (origins vs destinations-from-X). The single-function modules around it — `request`, `todayInPeru`, `parseTickets`, `readTicketPdf`, the `parse*` wire mappers — stay functions: they hold no state, so wrapping them would only produce a static-only class.

## The payload explains itself

Every field in `scheduleSchema` carries a `.describe()`. Zod turns those into `description` keys in the JSON Schema the SDK advertises in `tools/list`, so the model learns the semantics from the protocol instead of from prose someone has to read. Nothing about how to interpret a response belongs in the README.

Two rules follow from that:

- **A field that cannot be described honestly does not ship.** `ObjRestriccion` was dropped for this reason: it is route-scoped (`Origen`, `Destino`, `Aplica`, `IdProgramacion`), `Aplica` is always `true`, and its `Destino` does not even match the destination that was queried. It is _not_ seat-reservation state — that lives in the separate `GetCroquis` endpoint, which this server does not call. `Bus_Croquis_Id` went too; it is an internal chassis code with no meaning to a traveller, and `Servicio_Descripcion`'s leading class letter (`"D - Normal"`) is stripped for the same reason, leaving the commercial name.
- **A field must not need a caveat.** Emtrafesa sends `Precio_Piso2: 0` on single-deck buses, which reads as "the upper deck is free". The mapper omits `priceSecondDeck` when `Bus_Pisos` is 1, so absence carries the meaning instead of a misleading zero.

## `get-available-seats` and the seat map

`GetCroquis` is a POST taking `{ programacion_id, embarque_sucursal_id, desembarque_sucursal_id }` — all three, which is why the endpoint answers `[]` to any subset. It returns the bus's drawing: one object per seat _and_ per piece of furniture, each with pixel coordinates.

`parseSeatAvailability` keeps only `Objeto_Tipo_Id === 1` (the seats), drops the coordinates, and returns the free ones plus counts. Verified against production: its `availableSeats` matches the `Bus_AsientosLibres` the itinerary reports for the same departure.

**`Asiento_PasajeroSexo` is deliberately not exposed.** It is the sex of the passenger occupying each taken seat. Emtrafesa's own seat picker shows it, but relaying third-party personal data into an assistant's context is a different exposure, and nothing a traveller asks needs it. A test asserts it never reaches the output.

## Terminal ids are internal

`Terminal` carries an `id` because Emtrafesa's endpoints are keyed by it and `TerminalDirectory.resolve()` hands it to the repository. The **tools do not publish it**: `get-terminals` and `get-arrival-terminals` project their results to `{ name, address }` via `terminalSchema.omit({ id: true })`. No tool accepts a terminal id, so publishing one would advertise a handle nothing can be used with.

`Schedule.id` is the opposite case and stays published — `get-available-seats` takes it as `scheduleId`.
