# Eloquex: API Resources

`Laravex.Http.Resource` provides Laravel-style JSON API resources. A resource transforms a single model (or collection of models) into a JSON-serializable map, letting you control exactly which fields are exposed, conditionally include relation data, and add metadata.

## Introduction

Create a resource module under `app/Http/Resources/` using `use Laravex.Http.Resource`:

```elixir
defmodule App.Http.Resources.PostResource do
  use Laravex.Http.Resource

  def to_map(post) do
    merge(%{
      id:         post.id,
      title:      post.title,
      body:       post.body,
      created_at: post.created_at,
      user:       when_loaded(post, :user, &App.Http.Resources.UserResource.to_map/1),
      comments:   when_loaded(post, :comments)
    })
  end
end
```

## `to_map/1`

The only required callback. Return a map representing the resource. Use `merge/1` to automatically strip any `when_loaded` values that were not eagerly loaded.

## `when_loaded`

Conditionally include a relation only when it has been eager-loaded (via `Model.with/2` or `Model.load/2`). If the relation is **not** loaded, `when_loaded` returns a sentinel "missing" value that `merge/1` removes from the output map.

```elixir
# Include the raw relation value
when_loaded(post, :comments)

# Transform the loaded value with a function
when_loaded(post, :user, &App.Http.Resources.UserResource.to_map/1)

# Transform a list relation
when_loaded(post, :comments, fn comments ->
  Enum.map(comments, &App.Http.Resources.CommentResource.to_map/1)
end)
```

## `merge/1`

Strips any missing-value sentinels from the map so the final JSON never contains placeholder keys:

```elixir
def to_map(post) do
  merge(%{
    id:    post.id,
    title: post.title,
    tags:  when_loaded(post, :tags)   # omitted if not loaded
  })
end
```

## `merge_when`

Conditionally merge a sub-map based on a boolean condition:

```elixir
def to_map(post) do
  merge(%{id: post.id, title: post.title})
  |> Map.merge(merge_when(post.published, %{published_at: post.published_at}))
end
```

`merge_when(condition, attrs)` returns `merge(attrs)` when `condition` is truthy, or `%{}` otherwise.

## `additional`

Override `additional/1` to append metadata to every response:

```elixir
def additional(_post) do
  %{meta: %{version: "1.0"}}
end
```

The returned map is merged into the top-level response after the data key.

## `wrap`

By default every resource is wrapped under a `"data"` key. Override `wrap/0` to change this:

```elixir
def wrap, do: "post"    # => {"post": {...}}
def wrap, do: false     # => {...}  (no wrapping)
```

## Sending Resource Responses

```elixir
# Single resource
def show(request) do
  post =
    App.Models.Post.find_or_fail(request.route_params["post"])
    |> App.Models.Post.load(:user)

  App.Http.Resources.PostResource.make(post)
end
```

`make/1` calls `to_map/1`, wraps the result, merges `additional/1`, and returns a `%Laravex.Http.Response{}` with status 200 and `Content-Type: application/json`.

## Collections

```elixir
# Transform a list
json_list = App.Http.Resources.PostResource.collection(posts)

# Full JSON response for a collection
App.Http.Resources.PostResource.collection_response(posts)
```

## Paginated Responses

```elixir
def index(request) do
  page  = String.to_integer(Map.get(request.params, "page", "1"))
  pager = App.Models.Post.paginate(15, page, path: "/api/posts")

  App.Http.Resources.PostResource.paginated(pager)
end
```

`paginated/1` calls `Laravex.Http.Response.json_paginated/2`, which applies `to_map/1` to each row and embeds the pagination metadata.

## Full Example

```elixir
defmodule App.Http.Resources.UserResource do
  use Laravex.Http.Resource

  def wrap, do: "user"

  def to_map(user) do
    merge(%{
      id:         user.id,
      name:       user.name,
      email:      user.email,
      verified:   not is_nil(user.email_verified_at),
      posts:      when_loaded(user, :posts,
                    fn posts -> Enum.map(posts, &App.Http.Resources.PostResource.to_map/1) end),
      posts_count: when_loaded(user, :posts_count)
    })
    |> Map.merge(merge_when(user.is_admin, %{admin_since: user.created_at}))
  end

  def additional(_user), do: %{meta: %{api_version: "1"}}
end
```

```elixir
# In a controller:
users = App.Models.User.all()
users = App.Models.User.with(users, [:posts])

App.Http.Resources.UserResource.collection_response(users)
```

## See Also

- [[Eloquex]] — Model basics
- [[Eloquex-Relationships]] — `with/2` and `when_loaded/2`
- [[Pagination]] — `paginated/1` and pager maps
