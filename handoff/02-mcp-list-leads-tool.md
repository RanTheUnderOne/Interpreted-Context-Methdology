# Handoff: Implement `list_leads` MCP tool (secure, production-grade)

**For:** an AI/engineer with access to the `NadlanAi-Service` MCP server source (the one serving `https://prod-mcp.nadlanai.org/mcp`, v3.4.2).
**Goal:** add a read-only, tenant-scoped tool that lists a realtor's leads joined with their matching preferences, so the property-matching workflow can enumerate leads (no enumerate-all tool exists today).

> Prerequisite: the `lead_preferences.preferred_city` column from handoff 01 must exist first.

## Why this and not raw DB access

The workflow ships to a client. The client must get only finishing, purpose-built tools — never `service_role`, raw SQL, or cross-tenant reads. `list_leads` is the one missing read tool; properties are already covered by `search_real_estate_properties`, and writes by `update_lead_properties_to_offer`.

## Contract

```
list_leads(
  user_id: str,                 # required — owning realtor; the tenant boundary
  status: str | None = None,    # optional exact-status filter
  limit: int = 200,             # hard-capped server-side
  offset: int = 0               # pagination
) -> list[Lead]

Lead = {
  phone: str,
  full_name: str | None,
  status: str,
  transaction_type: "sale" | "rent" | None,
  budget: number | None,            # NIS
  rooms: number | None,
  preferred_city: str | None,
  properties_to_offer: number[]     # already-offered property IDs, to skip
}
```

Default behavior (no `status` passed): exclude `closed_won` and `closed_lost`.

## Implementation (matches the existing Python/pydantic MCP stack)

```python
CLOSED = ("closed_won", "closed_lost")

QUERY = """
    SELECT l.phone,
           l.full_name,
           l.status,
           l.properties_to_offer,
           p.transaction_type,
           p.budget,
           p.rooms,
           p.preferred_city
    FROM leads l
    LEFT JOIN lead_preferences p
           ON p.lead_id = l.id
          AND p.user_id = l.user_id
    WHERE l.user_id = $1
      AND ($2::text IS NOT NULL AND l.status = $2
           OR $2::text IS NULL AND l.status <> ALL($3))
    ORDER BY l.last_interaction DESC NULLS LAST
    LIMIT $4 OFFSET $5
"""

@mcp.tool()
async def list_leads(user_id: str,
                     status: str | None = None,
                     limit: int = 200,
                     offset: int = 0) -> list[dict]:
    """List a realtor's leads with matching preferences. Read-only, tenant-scoped."""
    limit = max(1, min(limit, 500))     # hard cap
    offset = max(0, offset)
    rows = await db.fetch(QUERY, user_id, status, list(CLOSED), limit, offset)
    return [dict(r) for r in rows]
```

## Security checklist (must all hold)

- **Parameterized only.** Every value goes through query parameters (`$1..$5`). No f-strings / string concatenation into SQL.
- **Tenant scoping is non-negotiable.** `WHERE l.user_id = $1` and the join's `AND p.user_id = l.user_id`. A caller must never receive another realtor's leads. Do not make `user_id` optional or defaultable.
- **Read-only.** `SELECT` only. The tool must not be able to write. Run it on a read path / role that lacks `INSERT/UPDATE/DELETE` if your server separates roles.
- **`service_role` stays server-side.** It is used only by the server process to reach the DB; it is never accepted from, returned to, or logged for the client.
- **Hard limit.** Cap `limit` (e.g. 500) regardless of caller input to prevent unbounded result sets.
- **No internal leakage.** On error, return a structured, generic message. Do not surface SQL, stack traces, or connection details to the client.
- **Validate inputs.** `user_id` non-empty; reject malformed UUIDs early if the column is a UUID.
- **No PII over-exposure.** Return only the fields in the contract. Do not `SELECT *`.

## Hardening recommendations (beyond the POC)

- The MCP gateway currently answers unauthenticated. Before client rollout, put authn in front (per-client token / mTLS) and bind each token to its `user_id` so a client cannot pass an arbitrary `user_id`.
- Add rate limiting per token.
- Audit-log every call: caller token, `user_id`, row count returned (not the rows).

## Verify after deploy

```bash
# init -> capture Mcp-Session-Id, then:
curl -s -X POST https://prod-mcp.nadlanai.org/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Mcp-Session-Id: <SESSION>" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{
        "name":"list_leads",
        "arguments":{"user_id":"fee1789f-e943-46db-b658-81d228d0a98c","limit":5}}}'
```

Expect: a JSON array of leads (empty `[]` until the POC seeds leads under that user_id), no error, no fields beyond the contract.
