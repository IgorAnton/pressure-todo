# Pressure todo

A todo app built with [Pressure](https://github.com/IgorAnton/Pressure) 0.5.0. It covers
accounts, a SQLite database and server-rendered pages:

- **Accounts:** sign up, log in and log out. Passwords are hashed with Argon2id, and a log-in
  takes as long for an unknown name as for a wrong password. After 5 wrong passwords a name is
  locked for 5 minutes, whatever address the guesses come from.
- **Sessions:** the logged-in user lives in Pressure's encrypted session cookie, so the server
  keeps no session table.
- **Todos:** add, tick and delete them, stored per user in `todo.db` (SQLite, through Blood's
  `sql` package). Migrations run at start-up.
- **Plain HTML forms:** every page works without JavaScript. Pages are `html` templates, which
  escape each value for where it lands, so nothing is escaped by hand.

## Run it

Needs Blood 0.0.28 and Clang 16 or newer.

```sh
blood build todo.main -o todo.exe
./todo.exe
```

Open http://localhost:8080. Use `localhost` rather than `127.0.0.1`: session cookies are
HTTPS-only, and browsers allow those over plain HTTP only on `localhost`. Set `SECURE_COOKIES=0`
to drop that flag, for example behind another host name in development.

On first run the app creates `todo.db` and a session key in `todo.secret`, so sessions survive
restarts. Set `APP_SECRET` (32 bytes or more) to use your own key instead. Deleting
`todo.secret` logs everyone out.

## Test it

```sh
blood test
```

The tests run the real app and database layer on an in-memory SQLite database. They check that
one account can't see or change another's todos, that passwords and duplicate names are
handled, and that forged sessions and cross-site posts are refused.

## How it fits together

| File | What it holds |
|---|---|
| `main.blood` | Routes, handlers, middleware, and the server |
| `store.blood` | The database: migrations, and the effects handlers call |
| `pages.blood` | The HTML pages, as `html` templates, and the stylesheet |
| `todo_tests.blood` | End-to-end tests |

Pressure handlers are pure, so they can't open the database themselves. Each one runs a typed
operation, such as `c.perform_op(add_op(), NewTodo { user, text }, changed)`, and the
`todo.Store` effects layer runs the SQL. The operations in `store.blood` fix the input and answer
types for both sides, so the compiler checks them. The user id in every operation comes from the
session, never from the form, and every todo query filters on it.

Forms are read with `c.bind_form`, answered with `c.see_other`, and errors reach the next page
through `c.flash` and `c.take_flash`.

Security, beyond Pressure's defaults:
- **Content-Security-Policy:** pages send a strict CSP, with no scripts at all, styles only from
  this site, forms that only post back to it, and no framing.
- **Cross-site posts:** Pressure's cross-origin protection refuses them (`403`), so the forms
  need no CSRF tokens.

## Limits

- **Unaudited crypto:** Blood's own cryptography is unaudited, and it hashes the passwords and
  seals the session cookie here.
- **Lockouts work both ways:** anyone can lock an account for 5 minutes by guessing wrong on
  purpose. That's the usual cost of account lockouts.
- **No per-address rate limit:** Pressure's rate limit needs a trusted proxy to identify
  clients. Behind a proxy, add `e.rate_limit(...)` with `trusted_proxies` as well.
- **One process:** SQLite allows one writer at a time, so the app serves from a single process.
