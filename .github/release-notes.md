relq 0.3.0 is out.

This is the first release from risinghq/relq. It is a correctness release: each
change closes a case where relq returned the wrong rows or the wrong type
without an error. Two of them reject code that 0.2.0 accepted.

`update()` and `delete_from()` now accept one `where()`. In 0.2.0 a second call
silently replaced the first predicate, so a delete could reach rows the first
predicate excluded. Combine the predicates with `&` instead.

`limit()` and `offset()` now accept only an `int`. A `bool` or `float` was
written into the SQL as text. SQLite also rejects `OFFSET` without `LIMIT`, so
relq now renders `LIMIT -1` before a bare offset on SQLite.

Reading rows is stricter and more accurate. SQLite boolean columns, which SQLite
returns as 0 and 1, now decode to `bool`; in 0.2.0 every generated adapter with
a boolean column failed to decode. A `datetime` no longer passes the `date`
decoder.

relq-codegen maps types exactly instead of by substring. On SQLite it follows
SQLite's documented affinity rules, so a column declared `hostname` is no longer
typed `str`, and the whole int family (`tinyint`, `mediumint`,
`unsigned big int`) maps to `int`. Tables such as `sqlitelog` are no longer
dropped as reserved. On PostgreSQL, `name` and `point` columns are no longer
generated as lists, and only the listed text types map to `str`.

The rest is project URLs, Dependabot and pinned tool updates.

## Breaking changes

A second `where()` on an update or delete raises `ValueError`:

```python
# 0.2.0: the second where() replaced the first
query = delete_from(users).where(users.org_id.eq(7)).where(users.active.is_false())

# 0.3.0
query = delete_from(users).where(users.org_id.eq(7) & users.active.is_false())
```

A non-int limit or offset raises `TypeError`:

```python
# 0.2.0: rendered as LIMIT True
query = select(users.id).from_(users).limit(True)

# 0.3.0
query = select(users.id).from_(users).limit(1)
```

Generated adapters can change type. Regenerate them with relq-codegen and run
your type checker. A PostgreSQL type that 0.2.0 matched by substring, and that
is not in the text list, now raises `CodegenError`; map it in a
`relq-codegen --config` file.

## Known problems

None known.

## What to do

Upgrade the distributions together:

```bash
uv add "relq[sqlite]==0.3.0"
uv add "relq[postgres]==0.3.0"
uv add "relq-migrate[codegen]==0.3.0"
```

Regenerate your adapters, then run your type checker and tests. Report problems
at https://github.com/risinghq/relq/issues.
