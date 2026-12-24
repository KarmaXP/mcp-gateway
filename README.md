<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="docs/assets/board-mobile.svg">
    <img src="docs/assets/board.svg" width="880" alt="Departures board reading mcp-gateway: tools/list merged, the list narrowed to k8s for the intent &quot;pod logs&quot;, calls routed to k8s and prom, and k8s__restart_deployment denied">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/KarmaXP/mcp-gateway/actions/workflows/ci.yml?query=branch%3Amain"><img src="https://img.shields.io/github/actions/workflow/status/KarmaXP/mcp-gateway/ci.yml?branch=main&style=flat-square&label=CI&logo=githubactions&logoColor=white" alt="CI"></a>
  <a href="scripts/check-coverage.sh"><img src="https://img.shields.io/badge/coverage-77%25-22c55e?style=flat-square" alt="Coverage"></a>
  <a href="go.mod"><img src="https://img.shields.io/github/go-mod/go-version/KarmaXP/mcp-gateway?style=flat-square&logo=go&logoColor=white&color=00ADD8" alt="Go"></a>
  <a href="docs/mcp-capabilities.md"><img src="https://img.shields.io/badge/MCP-2024--11--05-7C3AED?style=flat-square" alt="MCP"></a>
  <a href="docs/artifacts/openapi/openapi.yaml"><img src="https://img.shields.io/badge/OpenAPI-3.1-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white" alt="OpenAPI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-0969da?style=flat-square" alt="License"></a>
</p>

**MCP connects one client to one server.** With several agents and several tool servers, nobody can say who may restart production. This gateway puts one URL and one policy between them.

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="docs/assets/ticket-mobile.svg">
    <img src="docs/assets/ticket.svg" width="880" alt="Lab run on 2026-06-08: p95 0.94 ms with JWT, 353 calls a second, 0 errors in 10,594 calls, router mean 3.3 ms under load">
  </picture>
</p>

## Run it

```bash
git clone https://github.com/KarmaXP/mcp-gateway.git && cd mcp-gateway
make demo
```

No Docker, no config files. It leaves a gateway on `:18081` and prints the commands to call it by hand; `make stop` shuts it down.

## How a call gets through

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="docs/assets/security-mobile.svg">
    <img src="docs/assets/security.svg" width="880" alt="The path of a tools/call: identity (401), session (403), allow-list (-32003), routing (-32004), arguments (-32602), upstream (-32000)">
  </picture>
</p>

## Design decisions

| Decision | Because | The price |
|---|---|---|
| [SSE + POST, not WebSocket](docs/adr/0001-architecture-decisions.md) | Plain HTTP through proxies and load balancers | Hosts must read a stream and reconnect |
| [Local embeddings, not a hosted API](docs/adr/0001-architecture-decisions.md) | Tool names stay inside; no per-token bill | A sidecar to run |
| [Tools named `prefix__tool`](docs/adr/0005-tool-namespacing-and-opaque-ids.md) | Two upstreams can share a name | Prefixes must be unique |
| [Fail closed](docs/adr/0003-security-rar-jwt-merge-failmode.md) | A grant it cannot parse is a 401 | Opt-in: let it through with every tool denied |
| [Authorise tools only](docs/adr/0004-gateway-scope.md) | Tools are what act on your systems | Resources and prompts pass through |

## Operating it

| When | What happens |
|---|---|
| An upstream is down | Partial catalog, or a failed request in strict mode |
| The embedder is down | The router falls back to exact names |
| Policy changes | `SIGHUP` reloads the policy, no restart |
| You ask who called what | Allow and deny audit to logs or syslog, the caller pseudonymised with HMAC |
| You follow a call | OpenTelemetry traces per phase, metrics, a Grafana dashboard |

## Read the code

| For | Start at |
|---|---|
| Picking the tool | [`semantic_router_resolve.go`](internal/router/semantic_router_resolve.go) |
| Deciding who may call it | [`policy/engine.go`](internal/policy/engine.go) |
| The call path | [`tools_call.go`](internal/gateway/multiplex/tools_call.go) |
| Checking arguments | [`schema_validate.go`](internal/gateway/multiplex/schema_validate.go) |

## Limits

- Auth and rate limiting are off until you turn them on.
- Sessions live in memory, so scaling out needs sticky sessions.
- It speaks the HTTP+SSE transport of MCP 2024-11-05, not Streamable HTTP.
- There is no circuit breaker.
- `ROUTER_ALLOW_AUTO_RENAME`, off by default, can run a different allowed tool than the one asked for.

<p align="center">
  <a href="docs/README.md">Docs</a> ·
  <a href="docs/CONNECTING_AGENTS.md">Connect an agent</a> ·
  <a href="docs/ADDING_UPSTREAMS.md">Add an upstream</a> ·
  <a href="docs/errors.md">Errors</a> ·
  <a href="docs/evaluation/calibration-results.md">Benchmarks</a> ·
  <a href="CONTRIBUTING.md">Contributing</a> ·
  <a href="SECURITY.md">Security</a>
</p>
