# Mail

Laravex's mail system is implemented in `Laravex.Mail.Mailer`. It supports two mailers: `log` and `array`. Mailable modules can render Blade templates or provide a plain string body.

> **Note:** SMTP, Mailgun, Postmark, and other transport drivers are not available in Laravex. Use `MAIL_MAILER=log` for local development and `MAIL_MAILER=array` for tests.

---

## Configuration

Configure the mailer in `config/mail.exs`:

```elixir
%{
  "default" => Laravex.Env.get("MAIL_MAILER", "log"),
  "mailers" => %{
    "log"   => %{"transport" => "log"},
    "array" => %{"transport" => "array"}
  },
  "from" => %{
    "address" => Laravex.Env.get("MAIL_FROM_ADDRESS", "hello@example.com"),
    "name"    => Laravex.Env.get("MAIL_FROM_NAME", "Laravex App")
  }
}
```

| Mailer | Behaviour |
|---|---|
| `log` | Writes the full message (to, subject, body, from) to the application log via `Laravex.Log.Logger.info/2`. |
| `array` | Stores messages in ETS. Use with `Mailer.fake()` and `Mailer.assert_sent/1` in tests. |

---

## Writing Mailables

A mailable is any Elixir module that describes an email. Use the `Laravex.Mail.Mailable` macro for the standard `send/0` shorthand:

```elixir
defmodule App.Mail.WelcomeMail do
  use Laravex.Mail.Mailable

  def build do
    %{
      to:      "alice@example.com",
      subject: "Welcome to the app!",
      view:    "emails/welcome",
      data:    %{name: "Alice"}
    }
  end
end
```

`use Laravex.Mail.Mailable` injects a `send/0` function that calls `Laravex.Mail.Mailer.send(__MODULE__)`.

---

## Sending Mail

### Via a Mailable Module

```elixir
# Using the injected send/0
App.Mail.WelcomeMail.send()

# Or via the mailer directly
Laravex.Mail.Mailer.send(App.Mail.WelcomeMail)
```

### Via a Plain Map

You can bypass the mailable pattern and pass a map directly:

```elixir
Laravex.Mail.Mailer.send(%{
  to:      "alice@example.com",
  subject: "Your invoice",
  body:    "<h1>Invoice #1234</h1>",
  from:    "billing@example.com"
})
```

---

## Mailable Resolution

When `Mailer.send/1` receives a module name, it resolves the message by calling the module's functions in this order:

1. **`build/0`** — if present, the return value is used as the message map directly.
2. Otherwise, it calls:
   - `to/0` — recipient address
   - `subject/0` — email subject
   - `content/0` (optional) — plain string body
   - `view/0` (optional) — Blade template name
   - `data/0` (optional) — assigns passed to the view

The `from` address and name are merged in from `mail.from` config.

---

## Rendering Views

If a mailable specifies a `view`, the mailer renders the template from `resources/views/{view}.blade.php` (or `.html`) using `Laravex.View.render_string/2`, passing the `data` map as assigns.

```elixir
defmodule App.Mail.InvoiceMail do
  use Laravex.Mail.Mailable

  def build do
    %{
      to:      "alice@example.com",
      subject: "Invoice #1234",
      view:    "emails/invoice",
      data:    %{invoice_number: 1234, total: "99.00"}
    }
  end
end
```

```blade
{{-- resources/views/emails/invoice.blade.php --}}
<h1>Invoice #{{ invoice_number }}</h1>
<p>Total: ${{ total }}</p>
```

If `body` is provided alongside `view`, the `body` takes precedence.

---

## Generate a Mailable

```bash
./artisan make:mail InvoiceMail
```

This scaffolds a new mailable module at `app/Mail/InvoiceMail.ex`.

---

## Testing

### Activating the Fake

```elixir
Laravex.Mail.Mailer.fake()
```

Calling `fake/0` sets an application env flag and clears the in-memory store. While the fake is active, all mail sent via either driver is captured into ETS — no real mail is dispatched.

### Asserting Mail Was Sent

```elixir
Laravex.Mail.Mailer.fake()

App.Mail.WelcomeMail.send()

# Returns true if any captured message matches the predicate
Laravex.Mail.Mailer.assert_sent(fn msg ->
  msg.to == "alice@example.com"
end)

Laravex.Mail.Mailer.assert_sent(fn msg ->
  String.contains?(msg.subject, "Welcome")
end)
```

### Inspecting Sent Mail

```elixir
messages = Laravex.Mail.Mailer.sent()
# => [%{to: "alice@example.com", subject: "Welcome…", body: "…", from_address: "…"}]
```

---

## See Also

- [[Notifications]] — sending mail via the notification system
- [[Artisan-Console]] — `make:mail`
- [[Views]] — Blade template rendering
