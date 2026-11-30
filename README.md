# bezel

A web framework for [Quarz](https://quarz.dev), in the shape of
Phoenix: an immutable [Bezel::Conn] flows through plugs, a router and a
controller action, and comes out with a response. Data goes through
[rotor](https://github.com/quarz-lang/rotor) on PostgreSQL
([pg](https://github.com/quarz-lang/pg)). Nothing is looked up by
reflection at run time and no template is interpreted.

```toml
# Cog.toml of an application
[dependencies]
Bezel = { git = "https://github.com/quarz-lang/bezel", branch = "main" }
```

The API reference is at <https://bezel.api.quarz.dev>.

Work in progress (the plan is issue #1). What exists: the connection,
parameters, plugs, endpoints, configuration, error pages, [Bezel.start],
the built-in plugs, the router and controllers, and the HTML DSL with
forms over rotor's changesets, sessions, the flash, CSRF protection,
secure headers, host authorization, password hashes and signed tokens,
test helpers, the template compiler, and the `bezel` command.

```crystal
class Shop::Endpoint < Bezel::Endpoint
  override def self.plugs -> Array[Bezel::Plug]
    [Bezel::Plug::RequestId.new,
     Bezel::Plug::Logger.new,
     Bezel::Plug::SecureHeaders.new,       # before Static: files and error pages get them too
     Bezel::Plug::Static.new(at: "/", from: "priv/static"),
     Bezel::Plug::Parsers.new(parsers: [:urlencoded, :json], max_body: 1_048_576),
     Bezel::Plug::MethodOverride.new,
     Bezel::Plug::Head.new,
     Bezel::Plug::Timeout.new(15.seconds),
     Bezel.plug { |conn| conn.text("hello #{conn.params.fetch("name", "world")}") }]
  end
end

# BEZEL_HOST, PORT, DATABASE_URL, SECRET_KEY_BASE... from the environment, over
# the application's settings for its BEZEL_ENV (prod when unset: run with
# BEZEL_ENV=dev when developing)
Bezel.start(Shop::Endpoint, {dev: Bezel::Settings.new(database_url: "postgres://localhost/shop_dev"),
                             prod: Bezel::Settings.new(port: 8080)})
```

- **[Bezel::Conn]** is a `data` value: the request, the merged
  parameters ([Bezel::Params]: query, body, path; `params.int("id")`,
  `params["user"].fetch("email")`, a missing or malformed one a `400`),
  assigns, session and flash, and the response being made (status,
  headers, body, `halted?`). Every change makes a new one.
- **A plug** is a [Bezel::Plug] (`call(conn) -> Conn`, and `wrap` for
  one that acts around the rest, as [Logger] and `Timeout` do) or a
  block (`Bezel.plug { |conn| ... }`). A plug that answers halts the
  pipeline; an exception a plug raises halts it too, kept in the
  connection (`conn.error`) with what the plugs before it did.
- **The request log** ([Bezel::Plug::Logger]) writes one line per request to standard error, or gives each [Bezel::LogEvent] to `on_event`.
  - Through a program's own `Logger`, it takes the logger's level, format and fields. The event comes inside the request's operation, so with otel's `with_fields { otel.log_fields }` each line carries the request's `trace_id` and `span_id`:

  ```crystal
  LOG = Logger.new(STDOUT, format: Logger::Format::Json).with_fields { OTEL.log_fields }

  Bezel::Plug::Logger.new(->(e: Bezel::LogEvent) {
    LOG.info("request", method: e.method, path: e.path, status: e.status,
             duration_ms: e.duration.to_f * 1000.0, request_id: e.request_id)
  })
  # {"time":"…","level":"info","msg":"request","method":"GET","path":"/items","status":200,
  #  "duration_ms":0.07,"request_id":null,"trace_id":"7b44…","span_id":"4798…"}
  ```

  - Pass the event's fields, not `e.to_s`: a JSON logger keeps them queryable.
- **An endpoint** lists its plugs in `def self.plugs`. A request no plug
  answers is a `404`. An exception is answered with the error page:
  [Bezel::NotFound], [Bezel::Forbidden] and the other [HTTP::Error]s with
  their status, anything else with `500`, reported to the endpoint's
  `on_error`. In `dev` and `test` the page shows the exception, its
  backtrace and the request (HTML, or JSON for a JSON `Accept`); in
  `prod` it shows the status only. Headers the plugs set (the request
  id) stay on the error page. Its parameters are filtered: the value of
  a parameter whose name holds `passw`, `token`, `secret`, `_key`,
  `otp`, `cvv` or `cvc` (in any case, at any depth) shows `[FILTERED]`.
  `_key` needs its underscore: it hides `api_key` and `secret_key_base`,
  not `key` alone or `keyword`. An application adds its own names with
  [Bezel::Settings]'s `filter_parameters:` (a `String` is a part of the
  name, in any case; a `Regexp` a pattern), which add to the list.
- **[Bezel::Config]** reads `BEZEL_ENV` (`dev`, `test`, `prod`; `prod` when unset, so that a deploy that forgets it shows no backtraces), `BEZEL_HOST`,
  `BEZEL_PORT` (else `PORT`), `DATABASE_URL`, `BEZEL_POOL_SIZE`, `SECRET_KEY_BASE` (required in
  `prod`, 64 bytes or more), `BEZEL_TRUSTED_PROXIES`, `BEZEL_TLS_CERT`/`BEZEL_TLS_KEY`,
  `BEZEL_LOG_LEVEL` and `BEZEL_TRUST_TRACE_CONTEXT` over the application's own [Bezel::Settings] per
  environment. Outside `prod`, the server listens on `127.0.0.1` unless
  `BEZEL_HOST` says otherwise (`BEZEL_HOST=0.0.0.0` in a container), and without
  `SECRET_KEY_BASE` `dev` uses a random secret it keeps in
  `tmp/dev_secret` (made on first use; keep `tmp/` out of version
  control), `test` one per process. `Config#secret_key_base` is a
  `Bytes::Secret` (bezel#86; **breaking**: code reading it as a String
  calls `expose_bytes`, and `Bezel::Keys.derive` takes a secret), so
  `config.to_h` shows it as `#<Bytes::Secret>` and
  `JSON.generate(config)` raises `JSON::GeneratorError`; `ENV` still
  holds the String it came as. `Config#task?` tells a task's
  configuration whose secret is the placeholder (`for_task` in `prod`
  without one), which signs nothing.
- **Renamed variables** (bezel#133, **breaking**): bezel's own variables carry the `BEZEL_` prefix, and the old names are no longer read, with no warning, since an unprefixed `HOST` or `LOG_LEVEL` is often another program's:

  | Was | Now |
  |---|---|
  | `HOST` | `BEZEL_HOST` |
  | `TRUSTED_PROXIES` | `BEZEL_TRUSTED_PROXIES` |
  | `TLS_CERT`, `TLS_KEY` | `BEZEL_TLS_CERT`, `BEZEL_TLS_KEY` |
  | `LOG_LEVEL` | `BEZEL_LOG_LEVEL` |
  | `POOL_SIZE` | `BEZEL_POOL_SIZE` |

  `PORT`, `DATABASE_URL` and `SECRET_KEY_BASE` stay, as the conventions platforms set; `BEZEL_PORT` is read too and wins over `PORT`. A deployment that set an old name sets the new one; a program that builds `environ:` itself gives values instead (below).
- **Values, not variables** (bezel#133): a program with its own configuration gives bezel values, and names no variable.
  - `Config.load` and `for_task` take `env:` (`:dev`, `:test`, `:prod`) and `secret_key_base:` (a `String` or a `Bytes::Secret`). Each wins over its variable and is checked as the variable is, the error naming the keyword.
  - `Settings` carries the rest, the TLS paths included (`tls_cert:`, `tls_key:`).
  - With `environ: {}`, no variable is read:

  ```crystal
  config = Bezel::Config.load("shop", {prod: Bezel::Settings.new(port: 8080, database_url: url, tls_cert: cert, tls_key: key)},
                              env: :prod, secret_key_base: secret, environ: {})
  exit(Bezel.main(ARGV, Shop::Endpoint, router: Shop::Router, config: config))
  ```

  - `environ:` is for reading the variables from somewhere other than the process, such as a test's hash; `{}` reads none.
  - Without the keywords, everything is read as before.
- **The database URL:** pg answers md5, or no authentication at all, only
  from a server authenticated otherwise (a unix socket, or TLS verified
  against roots) unless the URL's `require_auth` lists them
  ([PG.connect]). A local development server that lets `localhost` in on
  `trust` (or md5) therefore needs `?require_auth=none` (or `md5`) in a
  TCP URL such as the generated `postgres://localhost/shop_dev`; a
  unix-socket URL (`postgres:///shop_dev?host=/var/run/postgresql`) or a
  server on scram-sha-256 needs nothing. The client's error names the
  setting to add. A `DATABASE_URL` without a password takes it from
  `PGPASSWORD`, through pg, which reads libpq's variables for what the
  URL leaves out (pg's README); `Config.load` checks the URL against the
  `environ` it is given.
- **[Bezel.start]** serves the endpoint with [HTTP::Server], opens a
  [PG::Pool] when there is a `DATABASE_URL`, and stops gracefully on
  `SIGTERM` and `SIGINT` (a second signal ends the process at once).
  `also:` runs services beside the server and stops them with it, as
  [Bezel.serve] does; `Bezel.main(…, also: […])` passes them on when it
  serves. A tracing subscriber's batch task is one:

  ```crystal
  otel = OTel::Subscriber.from_env
  Trace.subscribe(otel) unless otel.nil?
  also: Array[Bezel::Service] = []
  unless otel.nil?
    o = otel.as(OTel::Subscriber)
    also = [Bezel.service(run: -> { o.run }, shutdown: ->(g: Duration) { o.shutdown(g); nil })]
  end
  exit(Bezel.main(ARGV, Shop::Endpoint, Shop::Config.settings, router: Shop::Router, also: also))
  ```
- **[Bezel.serve]** does the same for several servers and services in
  one process: a public endpoint and an internal one on another port,
  and a job worker. Each server is made with [Bezel.server], the pool
  with [Bezel.open_pool], and anything else that runs and stops with
  them with [Bezel.service]:

  ```crystal
  config = Bezel::Config.load("shop", settings)
  app = Bezel::App.new(config, Bezel.open_pool(config))
  Bezel.serve([Bezel.server(Shop::Endpoint, app, port: 8080), Bezel.server(Shop::Internal, app, port: 8081)],
              grace: 25.seconds,
              also: [Bezel.service(run: -> { worker.run }, shutdown: ->(g: Duration) { worker.shutdown(g) })])
  ```

  `SIGTERM` shuts all of them down at once with the grace, `SIGINT`
  with one second, and a second signal ends the process. When one of
  them ends or raises, the others are shut down as well, and the first
  exception is raised again once all have stopped.
- **Trace context from callers:** a server takes a request's `traceparent` as its trace's parent. A listener facing callers it does not trust can refuse it with `trust_trace_context: false`, whose requests then start traces of their own (std's `HTTP::Server` keyword, quarz#1288).
  - It's given to `Bezel.server`, `Bezel.start` or `Bezel.main`, or with `BEZEL_TRUST_TRACE_CONTEXT=false` (or `Settings`' `trust_trace_context:`); `true` is the default. The keyword wins over the variable, which wins over the setting.
  - A value other than `true` or `false` (any case) is a `Bezel::ConfigError` when the configuration loads.
  - With two listeners, give it to the public one: `Bezel.server(Shop::Endpoint, app, port: 8080, trust_trace_context: false)`.

A router declares its routes in one `routes` block, checked where it is
compiled. A controller declares its plugs, one `plug` or `skip` line
each (a controller without plugs of its own writes none, and runs its
superclass's); each controller class gets its own dispatch to its
actions, which runs the plugs:

```crystal
class Shop::UsersController < Bezel::Controller
  plug :require_login, except: [:index, :show]

  def index(conn: Bezel::Conn) -> Bezel::Conn = text(conn, "users")
  def show(conn: Bezel::Conn) -> Bezel::Conn = text(conn, "user #{conn.params.int("id")}")
  # new, create, edit, update, delete ...

  private def require_login(conn: Bezel::Conn) -> Bezel::Conn = ...
end

class Shop::Router < Bezel::Router
  def self.browser -> Array[Bezel::Plug] = [Bezel::Plug::Accepts.new(["html"])]
  def self.api -> Array[Bezel::Plug] = [Bezel::Plug::Accepts.new(["json"])]

  routes do
    scope "/", pipeline: :browser do
      get "/", Shop::PageController, :home, as: "home"
      resources "/users", Shop::UsersController do
        resources "/posts", Shop::PostsController, only: [:index, :show]
      end
    end
    scope "/api", pipeline: :api, as: "api" do
      resources "/users", Shop::API::UsersController, except: [:new, :edit]
    end
  end
end

Shop::Router.user_path(id: 5)                       # => "/users/5"
Shop::Router.user_post_path(user_id: 5, id: 2)      # => "/users/5/posts/2"
```

- [Bezel::Plug::Accepts] chooses the response's format (`conn.format`)
  from `_format` or the Accept header among `html`, `json`, `text`,
  `xml` and `csv`, and those `types:` gives, each with its media types:
  `Accepts.new(["html", "doc"], types: {"doc" => ["application/vnd.example+json",
  "application/ld+json; profile=\"https://example.com/profile\""]})`.
  A media type's parameters take no part in the match unless the listed
  type names them, which the request must then carry with the same
  value. `conn.format_type` is the media type to answer with: of the
  format's types, the one the request asked for (the first listed for
  `*/*`, no Accept or `_format`). `conn.respond(body)` answers with it.
- A route whose controller lacks its action, a pipeline the router does
  not define, a controller plug that is not a method, and a route helper
  given a wrong keyword are compile errors. A helper's keywords are typed
  `Int | String` (`user_path(id: 5)` and `user_path(id: "5")` give one
  path), so a value of another class, nil included, is a compile error
  at the call too; the value is percent-encoded, and an empty, `.` or
  `..` segment raises `ArgumentError`.
- `resources` makes the seven routes (`index`, `new`, `create`, `show`,
  `edit`, `update` with `PATCH` and `PUT`, `delete`), `only:`/`except:`
  choose, and a block nests routes under `/{user_id}`.
- A controller's actions are its public methods taking one
  `Bezel::Conn` and returning one, those it inherits included (a method
  of a common superclass is an action of every subclass), but not
  `Bezel::Controller`'s own helpers (`text`, `redirect`, ...). A
  `private` or `protected` method is no action: helpers and plug methods
  are written `private`, as `require_login` above. `resources` routes
  all seven names unless `only:`/`except:` choose among them, and the
  controller must have each name routed as an action (a compile error
  otherwise): a public method of one of those names is what `resources`
  routes. An action is reached only through a route, whose action is
  fixed where the routes are declared, or through an application's own
  call of `dispatch`, which reaches any action by the name it is given.
- Matching is the standard [HTTP::Router]'s: the most specific pattern,
  `HEAD` by `GET`, `405` with `Allow` for another method's path.

Views are Quarz code: a view includes [Bezel::View], whose `html` (the
same as [Bezel.html]) gives a builder with a method per HTML element,
every text and attribute escaped, attributes as typed keywords
(`class_name:` is the `class` attribute, since `class` cannot name a
parameter; `class:` waits for quarz-lang/quarz#382). A layout is a
function taking the inner HTML; a component includes
[Bezel::Component]; a form over a changeset shows its values and, once
a save was tried (the changeset's `action` is set), its errors:

```crystal
module UserView
  include Bezel::View

  def self.edit(conn: Bezel::Conn, cs: Rotor::Changeset[User]) -> Bezel::Html
    html(conn) do |h|
      h.h1("Edit #{cs.data.name}")
      h.form_for(cs, action: Shop::Router.user_path(id: cs.data.id), method: :patch) do |f|
        f.label(:email)
        f.email_field(:email)
        f.errors(:email)
        f.submit("Save")
      end
      h.link("Delete", to: Shop::Router.user_path(id: cs.data.id), method: :delete, confirm: "Sure?")
    end
  end
end
```

- A misspelt attribute or one of the wrong type is a compile error;
  `attrs:` passes others (event handlers `on...` are refused), `data:`
  and `aria:` the `data-*` and `aria-*` ones.
- URL attributes, typed or given in `attrs:` (and `srcset`, a meta
  refresh), refuse `javascript:` and other schemes than http, https,
  mailto and tel (relative URLs are fine); `srcdoc` is refused; `<script>`
  and `<style>` refuse content that could end them. A `style` is escaped
  but not checked: do not build one from input.
- Forms carry the CSRF token (from `html(conn)`, once the CSRF
  plug sets it) and `_method`, name their fields `user[email]`, and show
  the input as typed for a field with errors. `link`'s `confirm:` writes
  `data-confirm` for the application's script.

Templates are HTML with Quarz expressions (`*.html.bz`), compiled ahead
of time into DSL code ([Bezel::Templates]; `bezel templates` writes
`src/views/generated/`, committed, with each template's digest in the
header). Nothing is interpreted at run time and the generated code is
type-checked and escaped as hand-written DSL code is:

```html
{args conn: Bezel::Conn, users: Array[User], banner: String}
<h1 class="title">Users</h1>
<ul :if={!users.empty?}>
  <li :for={u in users}><a href={Shop::Router.user_path(id: u.id)}>{u.name}</a></li>
</ul>
<Card title="Help">{users.size} users.<:footer>{raw(banner)}</:footer></Card>
```

- `{expr}` writes a value escaped (a [Bezel::Html] as it is, nil as
  nothing); `{raw(expr)}`, like [Bezel::Html.raw] in the code, writes a
  string unescaped, and nothing else does.
- `{args ...}` first declares the template's parameters, as a `def`'s.
- `:for`, `:if` and `:unless` repeat or guard an element. `:for` takes
  the head of a Quarz `for` comprehension: `:for={u in users}`,
  `:for={u in users when u.active?}`, `:for={k, v in totals}`, several
  iterators separated by commas (`:for={row in rows, cell in row}`).
  The source of an iterator is one expression; parenthesise anything
  unusual. A command call with arguments, a `;`, a call with a `do`
  block on a bare name (`(items do |i| i end)`), a line break after a
  `.` before a keyword, a `while`/`until` closed by `;` and followed by a
  `do` block, an `if` right after `?`, or a regular expression right
  after a block's `|a|` is written in parentheses. A condition is
  `when cond`: an `if`, `unless`, `and`, `or` or `then` after the
  source is an error that says so. The pattern is names, as block
  parameters are (`x`, `k, v`, `first, *rest`): one cannot take an
  element apart (`(a, b)`), since Quarz has no destructuring block
  parameters; name the element and use its parts in the content
  (`:for={pair in pairs}`, then `{pair[0]}`).
  `:if={expr}` writes the element when `expr` holds, `:unless={expr}`
  when it does not (not both on one element).
- A capitalised tag is a component (`<Card title="Help">` is
  `Card.new(title: "Help")`, the content its `content`; `<Admin::Card>`
  names a namespaced one), a lower-case tag is HTML. `<:footer>` is a
  slot (a `footer:` argument, a [Bezel::Html]).
- The earlier spellings `<-`, `{@args ...}` and `<.card>` are errors that
  name the new one.
- Code in braces is one expression the compiler can delimit as Quarz
  will: `/` and `%` are operators with a space on each side
  (`a.size / 2`) or start a literal after `(`, `[`, a comma, the
  opening brace, or a spaced `=~`, `=`, `=>`, `&&`, `||` or keyword
  argument (`gsub(/\s/, "")`, `s =~ /x/`); no `#` comments or heredocs.
- An unknown element or attribute, a boolean attribute given a string,
  an unclosed tag: an error naming the template's line. `<!-- -->` is
  a comment of the template, left out of the page.

A browser pipeline adds sessions and protection:

```crystal
def self.browser -> Array[Bezel::Plug]
  [Bezel::Plug::HostAuthorization.new(["shop.example"]),
   Bezel::Plug::Session.new(key: "_shop"),      # an encrypted cookie (AES-256-GCM)
   Bezel::Plug::Flash.new,
   Bezel::Plug::CSRF.new]                        # forms from Bezel.html(conn) carry the token
end
```

- The session holds strings (`conn.put_session("user_id", "7")`,
  `conn.session["user_id"]`), encrypted under a key derived from
  `SECRET_KEY_BASE`; its cookie is `HttpOnly`, `SameSite=Lax`, and
  `Secure` outside `dev`. A cookie that does not decrypt is an empty
  session.
- The flash lives one request: `conn.put_flash(:info, "Saved")` before a
  redirect, `conn.flash[:info]` after it.
- CSRF: unsafe methods need the session's token (masked per request) in
  `_csrf_token` or `X-CSRF-Token`, and a request from another origin
  (`Origin`, `Sec-Fetch-Site`) is refused.
- `Bezel::Password.hash/verify?/needs_rehash?` (argon2id, [Crypto::Argon2],
  with the cost of [Bezel::Settings]'s `password_params:`) and
  `Bezel::Token.sign/verify` (HMAC, expiring, bound to a purpose, and to
  a `fingerprint` such as the password hash so that a reset link stops
  working once used) for links sent by mail.
- An API pipeline can require a bearer token:
  `Bezel::Plug::BearerAuth.new(token: ENV["API_TOKEN"]?, realm: "api")`
  lets through only `Authorization: Bearer <token>` (compared in constant
  time) and answers anything else `401` with `WWW-Authenticate`; a nil or
  empty token refuses every request. The token may be a `Bytes::Secret`
  (`File.read_secret(path, chomp: true)`).
- `conn.session.renew` after a login drops the CSRF secret; `drop` then
  `put` starts a new session.

Tracing goes through the standard `Trace` module: a request is the
server's operation (`http.server.request`, reported by `HTTP::Server`),
and bezel adds events to it where a route matched: `http.server.route`
with the route's pattern (never the path) and `bezel.action` with the
controller and the action, and `bezel.error` with the exception's class
and the status when a request ends in an error page. Never a parameter,
the session, a cookie, a header or an exception's message
(`src/trace.qz`). With nothing subscribed each costs one `Trace.on?`
check.

An application is tested through its endpoint, in the test's task,
without sockets ([Bezel::Testing]):

```crystal
res = Bezel::Testing.get(Shop::Endpoint, "/users")
page = Bezel::Testing.html_response(res, 200)          # a parsed page
page.has_element?("form[action=\"/users\"] input[name=\"user[email]\"]")
page.has_text?("Users")

c = Bezel::Testing::Client.new(Shop::Endpoint, session_key: "_shop")   # keeps cookies
c.login_as({"user_id" => "7"})                          # the session cookie, as a login writes it
c.post("/users", params: {"user[email]" => "ann@example.com"})
c.flash[:info]                                          # => "Welcome", for the next request
c.follow_redirect                                       # which shows it (and takes it)
Bezel::Testing.json_response(c.get("/api/users"), 200)
```

Requests in tests skip the CSRF check (a flag of the test application,
refused in `prod`); `Bezel::Testing.app(skip_csrf: false)` tests it.

## The `bezel` command

`cli/` is the `bezel` executable (`cd cli && quarz build -o bezel`, then
put it on the PATH):

```sh
bezel new shop                  # an application: endpoint, router, a page, layout, test, CI
cd shop
bezel server                    # serves http://localhost:4000, restarting on changes
bezel gen controller about index team
bezel gen model tag name:string
bezel gen migration add_index_to_tags
bezel gen job send_welcome user_id:integer   # a divider job (src/jobs/), in Shop::Jobs.all
bezel jobs                      # runs the jobs: a divider worker (BEZEL_ENV=dev)
bezel gen resource post title:string body:text   # model, migration, controller, views, routes
bezel templates [--check]       # src/views/*/*.html.bz -> src/views/generated/ (Shop::PageView.home)
bezel migrations [--check]      # src/migrations.qz, the list of src/migrations/
bezel routes                    # the routes of Shop::Router
bezel migrate | rollback | status   # with DATABASE_URL (and BEZEL_ENV) set
bezel test
```

- The application's `src/main.qz` calls `Bezel.main(ARGV, Shop::Endpoint, settings, router:, migrations:)`:
  without arguments it serves; `routes`, `migrate [--to V]
  [--allow-out-of-order] [--lock-timeout MS] [--table NAME]`,
  `rollback [--steps N | --to V] [--lock-timeout MS] [--table NAME]` and
  `status [--table NAME]` are what `bezel` runs in it
  (`quarz run -- routes`); the migration commands need no
  SECRET_KEY_BASE.
- Migrations are `src/migrations/<version>_<name>.qz`, each a
  `Shop::Migrations::<Name> < Rotor::Migration`; `gen` writes them with a
  UTC timestamp and rewrites the list `Shop::Migrations.all`.
- `bezel gen` adds its routes before the router's `# bezel gen: routes`
  line.
- Background jobs are [divider](https://github.com/quarz-lang/divider)'s:
  a new application depends on it and runs its migrations with its own.
  `bezel gen job NAME [FIELD:TYPE...]` writes `src/jobs/<name>.qz` (a
  `Shop::Jobs::<Name> < Divider::Job`, with `data Args` and `job_args Args`
  when it has fields) and the list `Shop::Jobs.all` (src/jobs.qz).
  `src/main.qz` runs them on `quarz run -- jobs` (what `bezel jobs` runs;
  a compiled application: `./shop jobs`): a worker with a queue of 5 at
  once for each queue the jobs name; enqueue with
  `Shop::Jobs::SendWelcome.enqueue(repo: conn.repo, user_id: 42)`.
- `bezel server` runs the application with `BEZEL_ENV=dev` (unless set)
  and its output on the terminal. It looks for changes every half
  second: a changed source (`src/**/*.qz`), template (`*.html.bz`) or
  `Cog.toml` compiles the templates again and restarts the application
  (TERM, then KILL after 5 seconds). One that exits on its own (a compile
  error) is started again at the next change. Ctrl-C stops both.

## License

MIT No Attribution: see [LICENSE](LICENSE).
