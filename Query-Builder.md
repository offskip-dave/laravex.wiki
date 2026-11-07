# Query Builder

`Laravex.Database.Query` is a fluent, pipeline-style query builder that compiles to parameterized SQL executed against SQLite. It mirrors the Laravel Query Builder API closely.

## Getting Started

Start a query with `Query.table/1` (or `DB.table/1`):

```elixir
alias Laravex.Database.Query

users = Query.table("users") |> Query.get()
```

Every builder function returns a new `%Query{}` struct, making queries fully composable and side-effect free until a terminal function is called.

## Retrieving Results

```elixir
# All rows
Query.table("users") |> Query.get()
# => [%{"id" => 1, "name" => "Alice"}, ...]

# First row (adds LIMIT 1)
Query.table("users") |> Query.where("active", 1) |> Query.first()
# => %{"id" => 1, ...} | nil

# Single column value
Query.table("settings") |> Query.where("key", "app_name") |> Query.value("value")

# List of values
Query.table("users") |> Query.pluck("email")
# => ["alice@example.com", "bob@example.com"]
```

## Selecting Columns

```elixir
Query.table("users")
|> Query.select(["id", "name", "email"])
|> Query.get()

# Raw expression
Query.table("orders")
|> Query.select_raw("SUM(total) AS revenue")
|> Query.get()
```

## WHERE Clauses

```elixir
# Equality
Query.where(q, "status", "active")

# Comparison operator
Query.where(q, "age", ">", 18)

# OR WHERE
Query.or_where(q, "role", "admin")

# NULL checks
Query.where_null(q, "deleted_at")
Query.where_not_null(q, "email_verified_at")

# IN
Query.where_in(q, "id", [1, 2, 3])

# BETWEEN
Query.where_between(q, "created_at", start_dt, end_dt)

# Column comparison
Query.where_column(q, "updated_at", ">", "created_at")

# Raw fragment
Query.where_raw(q, "LENGTH(name) > ?", [5])
Query.or_where_raw(q, "role = 'admin'")
```

## Joins

```elixir
# INNER JOIN
Query.table("posts")
|> Query.join("users", "posts.user_id", "=", "users.id")
|> Query.select(["posts.id", "users.name"])
|> Query.get()

# LEFT JOIN
Query.table("users")
|> Query.left_join("orders", "users.id", "=", "orders.user_id")
|> Query.get()
```

## Ordering, Limiting, and Offsetting

```elixir
q
|> Query.order_by("created_at", "desc")
|> Query.order_by_desc("updated_at")  # shorthand
|> Query.limit(10)
|> Query.offset(20)
```

## Grouping and Aggregates

```elixir
# GROUP BY / HAVING
Query.table("orders")
|> Query.select(["user_id"])
|> Query.select_raw("SUM(total) AS total")
|> Query.group_by(["user_id"])
|> Query.having("total", ">", 100)
|> Query.get()

# Aggregate shortcuts
Query.table("orders") |> Query.count()
Query.table("orders") |> Query.sum("total")
Query.table("orders") |> Query.avg("total")
Query.table("orders") |> Query.max("total")
Query.table("orders") |> Query.min("total")

# EXISTS
Query.table("orders") |> Query.where("user_id", 42) |> Query.exists?()
```

## Inserting Records

```elixir
# Single row — returns the new row's ID
id = Query.insert("users", %{"name" => "Alice", "email" => "alice@example.com"})

# Multiple rows
Query.insert_all("tags", [
  %{"name" => "elixir"},
  %{"name" => "laravex"}
])
```

## Updating Records

```elixir
Query.table("users")
|> Query.where("id", 1)
|> Query.update(%{"name" => "Bob"})
```

## Deleting Records

```elixir
Query.table("users")
|> Query.where("active", 0)
|> Query.delete()
```

## Chunking Results

For large tables, process rows in chunks to avoid loading everything into memory:

```elixir
# Offset-based chunks
Query.table("users")
|> Query.chunk(100, fn rows ->
  Enum.each(rows, &send_email/1)
end)

# Keyset-based chunks (more efficient for large tables)
Query.table("users")
|> Query.chunk_by_id(100, fn rows ->
  Enum.each(rows, &send_email/1)
end)
```

`chunk_by_id/3` uses a cursor on the `id` column (or a custom `:column` override) and avoids the offset penalty of `chunk/3`.

## The DB Facade

`Laravex.Database.DB` delegates to `Query` and `Connection` for concise top-level access:

```elixir
alias Laravex.Database.DB

DB.table("users") |> Query.where("id", 1) |> Query.first()
DB.select("SELECT NOW()")
DB.statement("PRAGMA journal_mode=WAL")
DB.transaction(fn -> ... end)
```

## See Also

- [[Database]] — Connection configuration and raw SQL
- [[Migrations]] — Schema creation and Blueprint
- [[Eloquex]] — Model-based queries built on top of `Query`
- [[Pagination]] — `paginate/3` and `simple_paginate/3`
