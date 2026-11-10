# Building MCP Servers with FastAPI: Developer Guide (2026-07-28 spec)

Audience: backend developers who own FastAPI services and need to expose them to AI agents through the Model Context Protocol (MCP).

Status: written November 2026 against MCP spec revision **2026-07-28**, MCP Python SDK **2.x** and FastMCP **4.x**. Check the versions in section 3 against PyPI before you pin.

---

## 1. TL;DR

- Our standard: **turn existing FastAPI services into MCP servers with FastMCP 4**, then curate what is exposed.
- Target the **2026-07-28** spec from day one. FastMCP 4 serves it and still answers older clients from the same server.
- Minimum stack: **Python 3.10+, FastAPI 0.133.0+, Starlette 1.x, FastMCP 4.x (which pulls `mcp` 2.x).**
- Treat tool names, descriptions and schemas as the product. A model can only use what it can understand.
- Exclude admin, internal and destructive routes. Add purpose-built workflow tools where the REST API is too granular.
- Require auth on every remote server. Validate every argument. Log every call.

---

## 2. "MCP 2.0": what it actually is

There is no spec called "MCP 2.0". MCP uses **date-based versions**, and the current one is **2026-07-28**. People often call it "MCP 2.0" because:

- it is the biggest revision since MCP launched (a stateless core and breaking changes), and
- the official **MCP Python SDK jumped to version 2.0.0** on the same day to support it.

In this guide, "MCP 2.0" means: **the 2026-07-28 spec, implemented with MCP Python SDK 2.x and FastMCP 4.x.** Use the real version names in code, config and tickets so nobody pins the wrong thing.

| Term people use | What it really is |
|---|---|
| "MCP 2.0" (protocol) | Spec revision `2026-07-28` |
| "MCP 2.0" (Python) | `mcp` package 2.x (official Python SDK) |
| "FastMCP" | Standalone `fastmcp` package; v4 targets the 2026-07-28 spec |
| Previous spec | `2025-11-25` (handshake and sessions) |

---

## 3. Version compatibility: which FastAPI supports an MCP "2.0" server?

**FastAPI does not implement MCP itself.** MCP support comes from FastMCP (or the official `mcp` SDK), which runs on Starlette, the same framework FastAPI is built on. So the question is really "which FastAPI version works with the Starlette that FastMCP 4 needs?"

| Component | Minimum | Recommended | Why |
|---|---|---|---|
| Python | 3.10 | 3.12 | Minimum for both `mcp` 2.x and `fastmcp` 4.x |
| FastAPI | **0.133.0** | Latest 0.13x | 0.133.0 is the first release that supports Starlette 1.0+ |
| Starlette | 1.0 | Latest 1.x | FastMCP 4's HTTP stack runs on Starlette 1.x |
| fastmcp | 4.0.0 | Latest 4.1.x | First major version built on SDK 2.x; serves 2026-07-28 |
| mcp (official SDK) | 2.0.0 | Latest 2.x | Installed automatically by fastmcp 4 (`mcp>=2,<3`) |
| Protocol | 2026-07-28 | 2026-07-28 | Older clients (2024-11-05 to 2025-11-25) still negotiate their own revision |

### Recommended `pyproject.toml` pins

```toml
[project]
requires-python = ">=3.10"
dependencies = [
  "fastapi>=0.133.0",
  "starlette>=1.0",
  "fastmcp>=4.1,<5",     # pulls mcp>=2,<3
  "uvicorn[standard]",
  "httpx",
]
```

### Common upgrade traps

- **Old FastAPI pins Starlette below 1.0.** For example, FastAPI 0.109 requires `starlette<0.36`. pip will refuse to install it next to FastMCP 4. Upgrade FastAPI first.
- **Unbounded `mcp` dependency.** `pip install mcp` now installs 2.x. In SDK 2.x, `mcp.server.fastmcp` moved to `mcp.server.mcpserver`, and the `FastMCP` class there was renamed `MCPServer`. Code that imports `from mcp.server.fastmcp import FastMCP` breaks. Either migrate, or pin `mcp>=1.28,<2` until you do.
- **Standalone `fastmcp` is different.** `from fastmcp import FastMCP` (our standard) is unaffected by that rename. Just move to `fastmcp>=4`.
- **Other libraries in the same environment** (Gradio, older middleware) may still require `starlette<1`. Check with `pip check` or `uv pip tree` before upgrading.

### Verify your environment

```bash
python -c "import fastapi, starlette, fastmcp, mcp; \
print('fastapi', fastapi.__version__); print('starlette', starlette.__version__); \
print('fastmcp', fastmcp.__version__); print('mcp', mcp.__version__ if hasattr(mcp,'__version__') else 'installed')"
```

---

## 4. What changed in 2026-07-28 (and why you care)

| Area | Before (2025-11-25) | Now (2026-07-28) | Impact on your server |
|---|---|---|---|
| Sessions | `initialize` handshake, `Mcp-Session-Id` header | Every request is self-contained; version, client info and capabilities travel in `_meta`. Optional `server/discover` | Any request can hit any instance. No sticky sessions, no shared session store |
| Asking the user | Server called back to client (elicitation, sampling) over an open stream | **MRTR**: the tool returns `input_required`; the client retries with the answers | No long-held connections. Confirmations work on serverless |
| Routing | Gateways parsed the JSON body | `Mcp-Method` and `Mcp-Name` HTTP headers are required | Route, rate-limit and authorize at the gateway by tool name |
| Caching | Clients re-fetched tool lists | List results carry `ttlMs` and `cacheScope`, with deterministic order | Fewer calls; stable prompt caching on the client |
| Auth | Dynamic Client Registration common | RFC 9207 issuer validation, credentials bound to issuer, **CIMD preferred**, DCR deprecated | Use your IdP properly; plan to retire DCR |
| Long work | Experimental tasks | **Tasks extension**: return a handle, poll `tasks/get`, send input via `tasks/update` | Minutes or hours of work without an open request |
| Extensions | Ad hoc | Formal framework: Tasks, MCP Apps (interactive UI), Enterprise Managed Authorization | Opt-in features; both client and server must support them |
| Deprecated | — | Roots, Sampling, Logging, legacy HTTP+SSE transport (at least 12 months before removal) | Don't build new features on these |

---

## 5. Advantages: what you can do with an API-based MCP server

**Reuse what you already have.** Your FastAPI routes, Pydantic models, validation, OpenAPI docs and business logic become MCP tools. No second implementation to keep in sync.

**One integration, every AI client.** A single MCP server works with Claude, ChatGPT, Copilot, Cursor, VS Code, internal agents and anything else that speaks MCP. You stop writing one plugin per assistant.

**Scale like a normal web service (new in 2026-07-28).** With no protocol sessions you can:
- run many replicas behind a plain round-robin load balancer,
- autoscale to zero on serverless platforms (Cloud Run, Lambda, Cloudflare Workers, Azure Container Apps),
- deploy and roll back without draining long-lived connections.

**Govern at the gateway.** Because tool names are in HTTP headers, your API gateway, WAF or service mesh can allow, deny, rate-limit and meter per tool without parsing bodies.

**Enterprise auth.** Agents act with real user identities through your IdP (OAuth 2.1, issuer validation, enterprise-managed authorization), so existing permission models apply.

**Safe interactivity.** Ask the user to confirm ("this deletes 40 records, continue?") or fill a missing field mid-call, even on a stateless deployment.

**Long-running jobs.** Reports, exports, migrations and batch jobs can run as Tasks: return a handle, let the client poll.

**Rich UI in the chat.** With MCP Apps, a tool can return an interactive dashboard or form that renders inside a supporting AI client.

**Backward compatible.** FastMCP 4 answers both 2026-07-28 clients and older handshake clients from the same server, so you can upgrade before every client has.

**Example use cases**
- Support agent: look up orders, check refund eligibility, open a ticket.
- Developer agent: query deployment status, read logs, trigger a pipeline (with confirmation).
- Sales agent: pull account health, last invoices and open opportunities from internal APIs.
- Ops agent: run a long data export as a Task and post the link when done.

---

## 6. Architecture options

```
AI client (host + MCP client)
        │  MCP over Streamable HTTP  (Mcp-Method / Mcp-Name headers)
        ▼
API gateway / WAF  ──►  MCP server (FastMCP 4)  ──►  FastAPI service(s) / databases
```

| Option | What it is | When to use |
|---|---|---|
| **A. Generate from FastAPI** (our default) | `FastMCP.from_fastapi(app)` turns routes into tools; you curate with route maps and names | Existing, well-documented services |
| **B. Serve REST + MCP from one app** | Same as A, but the generated MCP routes are added to the FastAPI app | One deployable, one codebase |
| **C. Hybrid** | A or B, plus hand-written `@mcp.tool` workflow tools on the same server | Common tasks that need several API calls |

### Option A: generate an MCP server from your FastAPI app

```python
# mcp_server.py
import os

from fastmcp import FastMCP
from fastmcp.server.providers.openapi import RouteMap, MCPType

from app.main import app  # your existing FastAPI app

mcp = FastMCP.from_fastapi(
    app=app,
    name="Orders MCP",
    route_maps=[
        # Never expose admin or internal routes to agents
        RouteMap(pattern=r"^/admin/.*", mcp_type=MCPType.EXCLUDE),
        RouteMap(tags={"internal"}, mcp_type=MCPType.EXCLUDE),
    ],
    # Rename tools whose operation_id you can't change
    mcp_names={"legacy_ord_lookup_v2": "get_order_status"},
    # Headers FastMCP sends when it calls your API
    httpx_client_kwargs={"headers": {"Authorization": f"Bearer {os.environ['SERVICE_TOKEN']}"}},
)

if __name__ == "__main__":
    mcp.run(transport="http", host="0.0.0.0", port=8001)
```

Notes:
- By default **every route becomes a tool**. Curation is not optional.
- Route maps are checked in order; the first match wins. A final `RouteMap(mcp_type=MCPType.EXCLUDE)` turns this into an allowlist.
- Load real secrets from the environment or a secret manager, never from code.

### Option B: serve REST and MCP from the same FastAPI app

```python
# main.py
from fastapi import FastAPI
from fastmcp import FastMCP

from app.api import app as api_app

mcp = FastMCP.from_fastapi(app=api_app, name="Orders MCP")
mcp_app = mcp.http_app(path="/mcp")

app = FastAPI(
    title="Orders API + MCP",
    routes=[*mcp_app.routes, *api_app.routes],
    lifespan=mcp_app.lifespan,   # required, or the MCP app won't initialize
)
# REST at /orders/..., MCP at /mcp
```

If your app already has its own lifespan (database pools, etc.), combine them:

```python
from fastmcp.utilities.lifespan import combine_lifespans

app = FastAPI(lifespan=combine_lifespans(app_lifespan, mcp_app.lifespan))
app.mount("/mcp", mcp.http_app(path="/"))
```

Avoid app-wide `CORSMiddleware` when mounting an OAuth-protected MCP server; it can conflict with the OAuth discovery routes. Mount the API and MCP as separate sub-apps with their own middleware instead.

### Option C: add workflow tools to the generated server

```python
@mcp.tool
async def refund_last_order(customer_email: str, reason: str) -> dict:
    """Refund a customer's most recent delivered order.

    Use when the user asks to refund 'the last order' for a customer.
    Returns the refund ID and amount. Fails if the order is older than 30 days.
    """
    customer = await customers.get_by_email(customer_email)
    order = await orders.latest_delivered(customer.id)
    return await refunds.create(order.id, reason=reason, idempotency_key=f"refund-{order.id}")
```

One workflow tool beats asking the model to chain three or four raw API calls correctly.

---

## 7. Tool design best practices (the most important section)

The model only sees each tool's **name, description and input/output schema**. Design those as carefully as a public API.

### 7.1 One user intent per tool, named `verb_noun`
- Good: `get_order_status`, `list_customer_orders`, `cancel_order`.
- Bad: `get_order_orders__order_id__get` (FastAPI's auto name), `orderOps`, `process`.
- Always set `operation_id` on routes; it becomes the tool name.

### 7.2 The docstring is the tool description
Say three things: **what it does, when to use it (and when not), what it returns.**

### 7.3 Few, typed, constrained parameters
- Aim for 1–4 parameters.
- Use `Literal[...]` or `Enum` instead of free strings.
- Add `Field`/`Query`/`Path` constraints: `pattern`, `ge`/`le`, `max_length`.
- Put a description and an example format on every parameter.
- Accept identifiers the model actually has (email, order number). If the API needs an internal UUID, provide a lookup tool.

### 7.4 Return what the next step needs, nothing more
- Use a trimmed `response_model`, never raw database rows.
- Include IDs needed for follow-up calls.
- Put units in field names: `total_usd`, `eta_days`, `size_mb`.
- Prefer readable values (`"shipped"`) over codes (`3`).

### 7.5 Bound every list
- Default `limit` (e.g. 20) with a maximum (e.g. 100).
- Cursor or page token for more results; say so in the description.
- Filters for the common questions (status, date range, owner).

### 7.6 Errors the model can act on
Return 4xx with a `detail` that explains the fix. The model reads it and retries.
- Bad: `"Not found"`, a stack trace, a bare 500.
- Good: `"No order 'A10'. Order IDs look like 'A100'. Call list_customer_orders to find valid IDs."`

### 7.7 Separate reads from writes; make writes safe
- Keep lookups (`GET`) separate from changes (`POST/PUT/PATCH/DELETE`).
- Support an **idempotency key** on writes so retries don't double-charge or double-send.
- For destructive actions, offer `dry_run=true` that returns what *would* happen, or require a confirmation via MRTR.

### 7.8 Control exposure with tags
Tag routes (`tags=["internal"]`, `tags=["agent"]`) and use route maps to include or exclude them. REST clients keep the full API; agents get the curated subset.

### 7.9 Keep the tool count focused
Prefer a few well-scoped servers (orders, billing, support) over one server with 200 tools. Large tool lists hurt tool selection and cost context.

### 7.10 Version deliberately
Don't silently change what an existing tool does. Add `get_order_status_v2` or deprecate with a description note, then remove after a notice period.

### Reference route

```python
from typing import Literal
from fastapi import FastAPI, HTTPException, Path, Query
from pydantic import BaseModel, Field

app = FastAPI(title="Orders API")

class OrderStatus(BaseModel):
    order_id: str
    status: Literal["pending", "shipped", "delivered", "cancelled"]
    total_usd: float
    tracking_url: str | None = Field(None, description="Carrier link, set once shipped")

class OrderPage(BaseModel):
    orders: list[OrderStatus]
    next_cursor: str | None = Field(None, description="Pass to get the next page; null when done")

@app.get("/orders/{order_id}", operation_id="get_order_status", response_model=OrderStatus)
def get_order_status(
    order_id: str = Path(..., pattern=r"^[A-Z]\d{3,}$", description="Order number, e.g. 'A100'"),
):
    """Get one order's status, total and tracking link.

    Use when the user asks where an order is or what it cost.
    To find a customer's orders by email, use list_customer_orders instead.
    """
    order = ORDERS.get(order_id)
    if order is None:
        raise HTTPException(
            status_code=404,
            detail=f"No order '{order_id}'. Call list_customer_orders to find valid IDs.",
        )
    return order

@app.get("/customers/{email}/orders", operation_id="list_customer_orders", response_model=OrderPage)
def list_customer_orders(
    email: str = Path(..., description="Customer email address"),
    status: Literal["pending", "shipped", "delivered", "cancelled"] | None = Query(None),
    limit: int = Query(20, ge=1, le=100),
    cursor: str | None = Query(None, description="next_cursor from a previous call"),
):
    """List a customer's orders, newest first, 20 per page by default."""
    ...

@app.delete("/admin/orders/{order_id}", tags=["internal"])  # excluded from MCP
def purge_order(order_id: str):
    ...
```

---

## 8. Stateless design patterns (2026-07-28)

- **No session state.** Do not keep per-connection state in memory. Any request may land on a different replica.
- **Need state across calls? Return a handle.** e.g. `create_cart` returns `cart_id`; later tools take `cart_id` as an argument. The model can see and pass the handle, which is more reliable than hidden session state.
- **Asking the user mid-call (MRTR).** Instead of calling back to the client, the server returns `input_required` with what it needs; the client re-sends the original call with the answers. Use this for confirmations and missing fields. Check the FastMCP 4 docs for the elicitation API.
- **Long-running work (Tasks extension).** For jobs over a few seconds, return a task handle immediately; the client polls `tasks/get` and can send input with `tasks/update`. FastMCP provides this through its tasks support (`fastmcp-tasks` package).
- **Don't use deprecated features** in new code: server-initiated Sampling, Roots, Logging, or the legacy HTTP+SSE transport. FastMCP 4 has removed server-initiated sampling and roots from its server API.

---

## 9. Security

**Authentication**
- Every remote MCP server requires auth. The spec makes auth optional; we don't.
- Use our IdP via OAuth 2.1. Clients must validate the issuer (RFC 9207); prefer Client ID Metadata Documents (CIMD) over Dynamic Client Registration.
- Configure a FastMCP auth provider (for example a JWT verifier pointed at our IdP's JWKS) on the MCP server.

**Authorization**
- Act as the **calling user**, not a broad service account, wherever the API supports it.
- If a service account is unavoidable, scope it to exactly the tools exposed.
- Check permissions in the API, not just in the MCP layer.

**Input handling**
- Treat every tool argument as untrusted, same as a public API request.
- Never pass arguments into shell commands, `eval`, or string-built SQL.
- Block path traversal on file paths.
- Allowlist hosts for any tool that fetches a URL (prevents SSRF into internal networks).

**Output handling**
- Data from tickets, emails, docs and other user content may contain prompt injection. Return it as data, keep it clearly labelled, and never let it change what the server does.
- Redact secrets and personal data the agent doesn't need.

**Destructive actions**
- Require confirmation (MRTR) or `dry_run` first for deletes, payments, sends and permission changes.

**Supply chain**
- Pin exact versions in production; review upgrades.
- Run SAST and dependency scanning on MCP servers like any service.

---

## 10. Testing

### In-process tests with the FastMCP client

```python
import pytest
from fastmcp import Client
from mcp_server import mcp

@pytest.mark.asyncio
async def test_tools_are_curated():
    async with Client(mcp) as client:
        names = {t.name for t in await client.list_tools()}
    assert "get_order_status" in names
    assert not any(n.startswith("purge") for n in names)   # admin route excluded

@pytest.mark.asyncio
async def test_get_order_status():
    async with Client(mcp) as client:
        result = await client.call_tool("get_order_status", {"order_id": "A100"})
    assert result.data["status"] in {"pending", "shipped", "delivered", "cancelled"}
```

### Review tools the way the model sees them
In CI, dump every tool's name, description and input schema to a file and review diffs in PRs. Bad names and missing descriptions show up immediately.

### Model evals
Keep 10–30 realistic prompts per server ("where is order A100?", "refund the last order for jane@example.com") and check that a model picks the right tool with the right arguments. Run them when tools change.

### Compatibility
Test with at least one 2026-07-28 client and one older client, since FastMCP 4 serves both.

---

## 11. Deployment and operations

- **Transport:** Streamable HTTP for remote servers; stdio only for local developer tools.
- **Scaling:** stateless, so run N replicas behind a round-robin load balancer; no sticky sessions.
- **Gateway:** route and rate-limit on `Mcp-Method` / `Mcp-Name` headers; set per-tool limits for expensive or destructive tools.
- **Timeouts:** set timeouts on every outbound API call; move anything slow to a Task.
- **Logging:** log every tool call with user identity, tool name, arguments (secrets redacted), result status and latency.
- **Tracing:** propagate trace context from the MCP request into your API calls (OpenTelemetry).
- **Caching:** let clients cache tool lists (`ttlMs`); bump the cache when you change tools.
- **Health checks:** keep `/healthz` outside the MCP path.

---

## 12. Migration checklist (from FastMCP 2/3 or `mcp` 1.x)

1. Upgrade FastAPI to 0.133.0+ and Starlette to 1.x; run your API tests.
2. Upgrade `fastmcp` to `>=4.1,<5` (pulls `mcp` 2.x).
3. If you import from the official SDK, change `mcp.server.fastmcp` → `mcp.server.mcpserver` and `FastMCP` → `MCPServer`.
4. Remove any reliance on protocol sessions or `Mcp-Session-Id`; replace with explicit handles.
5. Replace server-initiated sampling/elicitation with MRTR; replace roots with explicit parameters.
6. Move long-running tools to the Tasks extension.
7. Switch any legacy HTTP+SSE endpoints to Streamable HTTP.
8. Review auth: issuer validation, CIMD, scoped credentials.
9. Re-run tool curation review (section 7) and model evals.
10. Test with both new and older MCP clients before rollout.

---

## 13. PR review checklist for MCP tools

- [ ] Every exposed route has an explicit `operation_id` in `verb_noun` form
- [ ] Every tool has a docstring: what, when to use (and not), what it returns
- [ ] Parameters are typed, constrained and described; 4 or fewer where possible
- [ ] Responses use a trimmed `response_model` with IDs and units
- [ ] List tools have a default limit, a max and a cursor
- [ ] Errors return actionable 4xx `detail` messages
- [ ] Writes support idempotency keys; destructive actions need confirmation or `dry_run`
- [ ] Admin/internal routes are excluded via route maps or tags
- [ ] No in-memory session state; handles used where state is needed
- [ ] Auth required; credentials scoped; no secrets in code
- [ ] Tool listing test and at least one call test per tool
- [ ] Model eval prompts updated

---

## 14. References

- MCP 2026-07-28 release post: https://blog.modelcontextprotocol.io/posts/2026-07-28/
- MCP specification (2026-07-28): https://modelcontextprotocol.io/specification/2026-07-28
- Changelog: https://modelcontextprotocol.io/specification/2026-07-28/changelog
- MCP Python SDK v2 docs and migration guide: https://py.sdk.modelcontextprotocol.io/v2/
- FastMCP FastAPI integration: https://gofastmcp.com/docs/integrations/fastapi
- FastMCP OpenAPI integration (route maps, names): https://gofastmcp.com/docs/integrations/openapi
- FastAPI release notes: https://fastapi.tiangolo.com/release-notes/
- OWASP practical guide for secure MCP server development: https://genai.owasp.org/resource/a-practical-guide-for-secure-mCP-server-development/
