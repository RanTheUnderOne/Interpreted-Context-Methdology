# Handoff: Add `preferred_city` to `lead_preferences`

**For:** an AI/engineer connected to the NadlanAI prod database with DDL (migration) rights.
**Goal:** add a structured column so lead→property matching can filter/rank by area.

## Context

- DB: PostgreSQL behind Supabase at `prod-supabase.nadlanai.org`.
- Table `public.lead_preferences` currently has: `id, lead_id, user_id, transaction_type, budget, rooms`.
- It has **no location field**. Lead's preferred city lives only in free-text `leads.ai_summary`.
- Matching needs a structured preferred city (city-adjacency ranking).

## Migration (idempotent)

```sql
ALTER TABLE public.lead_preferences
  ADD COLUMN IF NOT EXISTS preferred_city text;

-- Optional: speeds up city-scoped reads if the table grows.
CREATE INDEX IF NOT EXISTS idx_lead_preferences_preferred_city
  ON public.lead_preferences (preferred_city);
```

Run it through the normal migration path (Alembic — the DB already has an `alembic_version` table), not as an ad-hoc statement, so the schema stays reproducible.

## Verify

```sql
SELECT column_name, data_type
FROM information_schema.columns
WHERE table_schema = 'public'
  AND table_name = 'lead_preferences'
  AND column_name = 'preferred_city';
-- expect one row: preferred_city | text
```

## Notes

- Nullable on purpose: existing rows stay valid; the matcher treats `NULL` preferred_city as "no area constraint".
- Single city now. If multi-area is needed later, prefer a new `preferred_cities text[]` column over overloading this one.
- No backfill required for the POC (leads table is currently empty; POC seeds its own rows with `preferred_city` set).
