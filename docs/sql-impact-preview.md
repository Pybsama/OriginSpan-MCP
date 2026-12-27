# Preview a PostgreSQL column change

Run this local check before submitting a migration. Supply one proposed change and one or more post-change query files from the same database and search path. The preview parses SQL without a database, model, server or persistent index. Use only files you have approved. This standalone command reads the explicit paths directly, outside the registered application workflow.

## Reproduce a missed query

From an installed checkout, save the following as change.sql.

```sql
ALTER TABLE orders RENAME COLUMN customer_id TO buyer_id;
```

Save the following as report.sql.

```sql
SELECT o.customer_id FROM orders AS o;
SELECT customer_id FROM customers;
```

Run both views.

```console
originspan impact --migration change.sql report.sql
originspan impact --migration change.sql --format json report.sql
```

Expect one potential stale read at report.sql line 1. The customers column belongs to another table. Change the first query to the following form and repeat.

```sql
SELECT o.buyer_id AS customer_id FROM orders AS o;
```

Expect zero flagged reads. The legacy output alias does not read the removed column. Now add a wildcard query. Coverage should become partial and the JSON gaps array should explain why.

## What counts as evidence

- One unconditional ALTER TABLE RENAME COLUMN or DROP COLUMN. The command assumes the change will be applied. It cannot prove the prior schema or rollout order.
- Explicit single-table SELECT references, with optional table aliases. Identifiers follow SQLGlot PostgreSQL parsing. Qualify schemas consistently. Use one database and search path per invocation.
- Findings are grouped per statement and line. Paths appear as supplied. Do not publish reports containing sensitive paths or identifiers.
- Use regular UTF-8 .sql files up to 1 MiB each. A failed query parse leaves a gap for that file. Joins, stars, nested scopes and ambiguous ordering may also produce gaps. SQLGlot is a parser, not a database validator.
- Advisory completion returns zero including findings or gaps. Invalid migrations and file errors fail the command. Inspect both findings and gaps. Never infer deployment safety from an empty list.

No automatic Git comparison, embedded application queries, JPA bindings, dynamic SQL, general dependency traversal or runtime checks are included here. The existing review command retains its knowledge-review behavior.

## Contributor baseline

Initial source revision 044ad2046ee898fbfcbbc77ff647218ffac5fd7f. Use Python 3.12 and the repository test extra. Run the focused check with `python -m pytest -q tests/test_sql_impact.py` and the complete suite with `python -m pytest -q`. Record environment, revision and any skips separately. For each new pattern include a true match, unrelated object, ambiguous case and exact location check. Track changes in #154.
