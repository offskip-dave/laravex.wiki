# Eloquex

Eloquex is Laravex's Eloquent-shaped ORM. It sits on top of [[Database]] (SQLite via the `sqlite3` CLI) and provides an expressive, model-centric interface for all database interactions.

## Introduction

The core module is `Laravex.Eloquex.Model`. Every Eloquex model is a plain Elixir struct with schema-aware class methods, automatic casting, dirty tracking, soft deletes, relations, and pagination.

> `Laravex.Database.Model` is the lower-level compatibility layer. Prefer `use Laravex.Eloquex.Model` for new code.

## Defining a Model

```elixir
defmodule App.Models.Post do
  use Laravex.Eloquex.Model, table: "posts"

  # Struct fields — one per database column
  defstruct [
    :id,
    :user_id,
    :title,
    :body,
    :published,
    :created_at,
    :updated_at
  ]

  # Relations (see Eloquex-Relationships)
  def relations do
    [
      belongs_to(:user, App.Models.User),
      has_many(:comments, App.Models.Comment)
    ]
  end

  # Type casts (see Eloquex-Mutators)
  def casts do
    %{published: :boolean}
  end

  # Mass-assignment allow-list
  def fillable do
    ["title", "body", "published", "user_id"]
  end
end
```

The `table:` option is required. Struct fields must match column names.

## Retrieving Models

```elixir
# All rows
posts = App.Models.Post.all()

# Single record by primary key
post = App.Models.Post.find(1)        # returns nil if not found
post = App.Models.Post.find_or_fail(1) # raises ModelNotFoundException

# First record
post = App.Models.Post.first()

# Query builder access
posts =
  App.Models.Post.query()
  |> Laravex.Database.Query.where("published", 1)
  |> Laravex.Database.Query.order_by("created_at", "desc")
  |> Laravex.Database.Query.get()
  |> Enum.map(&App.Models.Post.from_row/1)
```

`query/0` returns a `%Laravex.Database.Query{}` scoped to the model's table, with any registered global scopes applied.

## Creating Records

```elixir
post = App.Models.Post.create(%{
  "title"     => "Hello Laravex",
  "body"      => "An introduction.",
  "user_id"   => 1,
  "published" => true
})
# => %App.Models.Post{id: 1, title: "Hello Laravex", ...}
```

`create/1` runs the attributes through `fillable?/2`, applies casts and mutators, then issues an `INSERT RETURNING id`.

## Updating Records

```elixir
post = %{post | title: "Updated Title"}
post = App.Models.Post.save(post)
```

`save/1` detects changed fields via dirty tracking and issues a targeted `UPDATE`. Unchanged fields are not sent to the database.

## Deleting Records

```elixir
App.Models.Post.delete(post)   # soft delete if `soft_deletes: true`
App.Models.Post.force_delete(post)  # always hard-deletes
```

## Soft Deletes

Enable by passing `soft_deletes: true`:

```elixir
use Laravex.Eloquex.Model, table: "posts", soft_deletes: true
```

`delete/1` sets `deleted_at` instead of removing the row. `query/0` automatically excludes soft-deleted rows with `WHERE deleted_at IS NULL`.

```elixir
App.Models.Post.with_trashed()   # all rows including deleted
App.Models.Post.only_trashed()   # only deleted rows
App.Models.Post.restore(post)    # clears deleted_at
```

## First-or-Create / Update-or-Create

```elixir
# Find matching record or create it
user = App.Models.User.first_or_create(
  %{"email" => "alice@example.com"},
  %{"name" => "Alice"}
)

# Find and update, or create
user = App.Models.User.update_or_create(
  %{"email" => "alice@example.com"},
  %{"name" => "Alice Updated"}
)
```

## Scopes

### Local Scopes

```elixir
defmodule App.Models.Post do
  use Laravex.Eloquex.Model, table: "posts"
  import Laravex.Eloquex.Model, only: [scope: 2]

  scope :published do
    Laravex.Database.Query.where(query, "published", 1)
  end

  scope :recent do
    Laravex.Database.Query.order_by(query, "created_at", "desc")
  end
end

# Usage
App.Models.Post.scope(App.Models.Post.query(), :published)
|> Laravex.Database.Query.get()
```

### Global Scopes

```elixir
import Laravex.Eloquex.Model, only: [global_scope: 2]

global_scope :published do
  Laravex.Database.Query.where(query, "published", 1)
end
```

Applied automatically to every `query/0` call unless `query(without_global_scopes: true)` is used.

## Pagination

```elixir
pager = App.Models.Post.paginate(15, page, path: "/posts")
pager = App.Models.Post.simple_paginate(15, page, path: "/posts")
```

See [[Pagination]] for the full pager map format and link rendering.

## Increments & Touch

```elixir
App.Models.Post.increment(post, :views)        # +1
App.Models.Post.decrement(post, :views, 5)     # -5
App.Models.Post.touch(post)                    # sets updated_at to now
```

## See Also

- [[Eloquex-Relationships]] — `has_many`, `belongs_to`, `attach/detach/sync`
- [[Eloquex-Mutators]] — Casts, accessors, `fillable`, soft deletes
- [[Eloquex-Resources]] — JSON API resources
- [[Eloquex-Factories]] — Test data factories
- [[Migrations]] — Schema definition
