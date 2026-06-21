# POC Test Log (rollback ledger)

Every row written to prod for the property-matching POC. Use this to clean up.

- **Target realtor (user_id):** `fee1789f-e943-46db-b658-81d228d0a98c` (nadlanai.solutions / "Nadlanai")
- **Isolation:** dummy leads only. Phones `972000000001..003`. `full_name` prefixed `[POC-TEST]`.
- **Properties:** NOT seeded. Matching reuses the realtor's existing 4 properties (ids 1, 2, 3, 9). Properties are never modified.

## Seeded leads

| Phone | full_name | transaction_type | budget | preferred_city | created via |
|-------|-----------|------------------|--------|----------------|-------------|
| (pending seed) | | | | | |

## Writes made by the workflow (03-assign)

| Phone | properties_to_offer set | when |
|-------|-------------------------|------|

## Cleanup

To remove all POC data (run with service_role):
```
DELETE FROM lead_preferences WHERE lead_id IN (SELECT id FROM leads WHERE phone LIKE '9720000000%');
DELETE FROM leads WHERE phone LIKE '9720000000%';
```
Properties untouched, so nothing to revert there.
