# Skill: Database

## Migration Conventions

Every schema change must be a versioned migration file. Never alter the database schema manually or in application startup code.

Migration file naming:
```
{timestamp}_{imperative_description}.sql
e.g. 20260425_add_users_email_index.sql
```

**Every migration must have a down migration.** If you write an `up`, you write a `down`:
```sql
-- up
ALTER TABLE users ADD COLUMN phone VARCHAR(20);

-- down
ALTER TABLE users DROP COLUMN phone;
```

---

## Schema Change Safety

Before running a migration on production data, ask:

| Question | Risk if No |
|----------|-----------|
| Can this run without locking the table? | Downtime on large tables |
| Is the new column nullable or has a default? | Existing rows break inserts |
| Does removing a column break live code still reading it? | Runtime errors before deploy |
| Does adding an index block writes during build? | Write slowdown / timeout |

For large tables (>1M rows), prefer online/concurrent operations:
```sql
-- PostgreSQL — non-blocking index
CREATE INDEX CONCURRENTLY idx_users_email ON users(email);
```

---

## Query Safety

- Always use parameterised queries — never string-concatenate SQL
- Limit query results in application code: add `LIMIT` to any query that could return unbounded rows
- Use transactions for operations that must succeed or fail together
- Do not load entire large tables into memory — paginate or stream

```js
// ✅ Parameterised
db.query('SELECT * FROM users WHERE id = $1', [userId])

// ❌ Never
db.query(`SELECT * FROM users WHERE id = '${userId}'`)
```

---

## Indexing

Add an index when:
- A column is used in a `WHERE`, `JOIN ON`, or `ORDER BY` clause in frequent queries
- A foreign key column (many databases don't auto-index these)
- A column used for uniqueness checking

Do not over-index — every index slows down writes. Note new indexes in the PR description.

---

## Data Integrity

- Use foreign key constraints to enforce relationships — do not rely on application code alone
- Use `NOT NULL` for fields that must always have a value
- Use `UNIQUE` constraints for fields that must be unique — do not enforce uniqueness only in application code
- Prefer database-level defaults over application-level defaults for simple values

---

## Sensitive Data

- Never store plaintext passwords — hash with bcrypt/argon2
- Encrypt PII columns at rest if required by compliance
- Do not log query results that contain sensitive data
- When writing seeds or fixtures, use fake data — never copy production records
