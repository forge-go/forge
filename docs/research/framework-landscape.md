# Framework Landscape Research

**Status:** In progress — preliminary design findings recorded; full comparison and maintenance review incomplete.  
**Last reviewed:** 2026-12-14

## Purpose

Determine what Forge can credibly improve compared with existing Go frameworks and assembling an application from standard Go packages. Do not claim differentiation until this research is complete.

## Comparators and current research status

| Project | What it helps us examine | Current evidence status |
|---|---|---|
| Buffalo | Integrated Rails-like workflow, generators, MVC conventions, persistence and full-stack tooling | v1.1.4 core source and official workflow docs reviewed; archived CLI source audit recorded; maintenance caveat and generator write-semantics limits documented; user validation pending |
| Beego | Full-stack conventions, MVC, routing modes, modular components and tooling | v2.3.10 router/controller/filter, CLI, modular capability, ORM integration, and route-conflict behavior reviewed; maintenance snapshot reviewed 2026-12-14 |
| Gin | HTTP routing, middleware, context ergonomics, ecosystem and performance claims | v1.12.0 router/context/error source and route tests reviewed; release/maintenance snapshot reviewed 2026-12-14 |
| Echo | HTTP handler/context ergonomics, middleware, errors and standard HTTP integration | Context/middleware docs reviewed; full runtime and version review pending |
| Fiber | Express-inspired API, fasthttp runtime, adapters and compatibility trade-offs | v3 adaptor/runtime docs reviewed; maintenance and benchmark review pending |
| Go standard library | `net/http`, request lifecycle, handlers, context, testing and server ownership | Official package documentation reviewed; design implications still being consolidated |

## Preliminary findings (not final conclusions)

### Integrated application frameworks

Buffalo and Beego demonstrate that Go frameworks can provide more than routing: conventions, project structure, generators, controller organization, and integrated capabilities. This is relevant to Forge's Rails-inspired developer-experience goal.

- Buffalo documents a conventional project structure with an `actions` controller area, a `cmd` entry point, and optional database, asset, task, and template directories.
- Beego offers a broader full-stack MVC and modular framework approach. Its automatic routing is a useful example of convenience that can involve discovery/reflection trade-offs.

**Forge implication:** adopt predictable conventions and useful scaffolding, but keep generated output inspectable and optional capabilities modular. Do not infer that Forge has a unique market position from this comparison alone.

### Beego: source-level routing, controller lifecycle, and filters

**Evidence baseline:** Beego v2.3.10 source, pinned to the `v2.3.10` tag and reviewed 2026-12-07. The observations below are from `server/web/router.go` and `server/web/tree.go`, not inferred solely from overview documentation.

**Routing modes verified in source**

- **Explicit function routes:** methods such as `Get`, `Post`, and `AddMethod` register a Beego `HandleFunc` against a path.
- **Explicit controller routes:** `Add(pattern, controller, options...)` registers a controller type and optional method mappings. When no method mapping is supplied, the route is inserted into each supported HTTP-method router; the request method is then used to select the controller action.
- **Automatic controller routes:** `AddAuto` / `AddAutoPrefix` enumerate exported methods on a controller type using reflection, excluding methods inherited from the base `Controller` set. The generated URL shape is based on controller and method names.
- **Standard HTTP handlers:** the router has a handler route type holding an `http.Handler`, and dispatch calls its `ServeHTTP` method directly. This confirms that standard handler interoperability is present in Beego's router; it is not unique to Forge.

**Controller construction and lifecycle verified in source**

- Explicit controller registration stores the controller type and a prototype value.
- At request dispatch, Beego allocates a new controller value with reflection, checks that it implements `ControllerInterface`, and copies settable fields from the registered prototype into the request's controller instance.
- The request lifecycle invokes `Init`, `Prepare`, XSRF-related hooks when configured, `URLMapping`, the selected action, optional rendering, and `Finish`.
- This is not constructor-based dependency injection. The source path shown constructs via `reflect.New` and copies fields; it does not call an application-provided constructor. Field copying is shallow, so pointer-valued dependencies remain shared references.

**Router matching verified in source**

- The controller registry maintains a router tree per HTTP method.
- The tree separates fixed path segments, wildcard segments, and terminal leaves.
- Matching checks fixed segments before falling back to wildcard matching.
- Registration prepends leaf entries, and matching returns the first matching leaf encountered. The inspected implementation does not expose an explicit duplicate-route conflict error at the `AddRouter` insertion point. Exact duplicate/overlap behavior therefore needs dedicated tests before making stronger precedence claims.

**Filters and middleware verified in source**

- Beego defines five filter positions: `BeforeStatic`, `BeforeRouter`, `BeforeExec`, `AfterExec`, and `FinishRouter`.
- Filters are registered by path pattern and position. A filter can short-circuit the remaining processing by reporting that it has handled the request.
- `FilterChain` has onion-style composition: each chain receives `next`, and the returned filter must call `next(ctx)` to continue. The framework builds this chain during router initialization.
- This is richer than a single undifferentiated middleware list. It also means lifecycle stage and short-circuit semantics must be documented and tested.

**HTTP runtime and request context**

- `ControllerRegister` implements `http.Handler` through `ServeHTTP`.
- Each request obtains a Beego context from a `sync.Pool`, resets it with the current writer and request, and returns it to the pool after dispatch.
- Request-scoped context reuse is an implementation detail with a strict lifecycle: callers must not retain the pooled context after request completion. Forge should avoid exposing pooled request objects in a way that invites retention.

**Interpretation for Forge**

1. Keep explicit routes as the default. Beego itself demonstrates that explicit registration and reflection-based auto routes can coexist; Forge can offer convention-based generators without runtime method discovery.
2. Do not treat standard `http.Handler` support as a differentiator by itself. Forge's value, if any, must be in the quality of the shared route/middleware contract and its native returned-error API.
3. Prefer application-owned constructor wiring over reflection allocation plus prototype-field copying. Beego's lifecycle is convenient and mature, but its controller instantiation mechanism is materially different from Forge's accepted explicit dependency-ownership principle.
4. Define route conflict behavior as a first-class contract: duplicate exact routes, static-versus-parameter overlaps, method-specific overlaps, and registration order must have deterministic outcomes and tests.
5. If Forge supports middleware groups/stages, specify the order, short-circuit behavior, and whether post-handler work runs after errors or panics. Beego's five filter positions and onion chain show why the contract needs precision.
6. Never let a pooled request context escape its request lifetime. This is a useful warning for any future Forge context implementation.

These findings do not establish that Beego is unsafe or unsuitable. They identify implementation trade-offs and specific tests Forge should require.

### HTTP-focused frameworks

- Gin documents method/path routing, route groups, and middleware at global, group, and per-route levels. Its middleware chain uses `Next` to continue execution.
- Echo exposes a context-based handler API with request/response helpers and middleware. Its current documentation uses a concrete context passed to handlers.
- Fiber v3 uses fasthttp as its underlying runtime and documents an adaptor package for interoperability with `net/http`. Adapted standard handlers retain standard-library semantics and do not gain Fiber context functionality; the adapter has compatibility/performance trade-offs.

**Forge implication:** a convenient framework context is a viable developer-experience choice, but it does not require replacing `net/http`. The runtime choice and handler API choice are separate architectural decisions.

### Go standard library

The `net/http` Handler contract is `ServeHTTP(ResponseWriter, *Request)`. It has no returned error value. A handler completes its response by writing through the ResponseWriter and returning. Request context carries cancellation/deadline signals and should be propagated to downstream operations.

**Forge implication:** if Forge adds a native `func(*forge.Context) error` handler, it must document how that contract differs from `http.Handler`. Standard handlers can be adapted into the router, but they cannot participate in returned-error propagation without an explicit application-defined convention.

## Preliminary design comparison

This table captures the design direction being evaluated, not a complete feature audit or benchmark.

| Concern | Buffalo / Beego | Gin | Echo | Fiber v3 | Standard `net/http` | Forge proposal |
|---|---|---|---|---|---|---|
| Primary scope | Integrated/full-stack application framework | HTTP framework | HTTP framework | Express-inspired HTTP framework | HTTP primitives | API-first application framework |
| Handler ergonomics | Controller/action conventions | `*gin.Context` | `*echo.Context` | `fiber.Ctx` | `http.Handler` | Native `*forge.Context` plus standard handlers |
| Runtime foundation | Framework-specific composition | net/http-based | net/http-based | fasthttp | Standard implementation | net/http |
| Middleware | Integrated | Global/group/route | Middleware ecosystem | Middleware ecosystem | Handler composition | Shared pipeline; contract to be designed |
| MVC requirement | Stronger conventions | Not required | Not required | Not required | None | Optional |
| Project scaffolding | Integrated generators/tooling | Not central to core router | CLI/tooling ecosystem varies | CLI/tooling ecosystem varies | None built in | Minimal convention-ready scaffold proposed |
| Dependency ownership | Framework/application patterns vary | Application-defined | Application-defined | Application-defined | Application-defined | Application-owned explicit wiring |
| Standard handler reuse | Verify per integration | Verify exact adapter/API | Verify exact adapter/API | Explicit adaptor documented | Native | First-class requirement, design/tests pending |

Do not interpret this matrix as a ranking. It identifies the architectural choices Forge must validate.

## Forge's current working direction

The following decisions reflect the design discussions and are proposed for validation. They are not all accepted public API decisions.

1. Keep Go `net/http` as the runtime foundation.
2. Explore a concrete, request-scoped `*forge.Context` for native handlers.
3. Support both native Forge handlers and standard `http.Handler` / `http.HandlerFunc` handlers through one router/middleware foundation.
4. Treat MVC as optional. Support functional handlers, struct-based controllers, and feature-oriented organization.
5. Use constructor injection and application-owned dependency wiring; avoid a runtime dependency container.
6. Return errors from native Forge handlers and centralize their HTTP error mapping. Standard handlers retain their normal response-writing contract.
7. Generate a minimal but convention-ready project with one small vertical slice and optional generators.
8. Keep route registration explicit and generated source deterministic and inspectable.

See [ADR-0002: Handler API and application styles](../architecture/adr/0002-handler-api-and-application-styles.md) for the proposed design, alternatives, risks, and verification requirements.


### Bee CLI: project and source-code generation

**Evidence baseline:** Bee CLI source at commit `8cda2268278ea942bd4101f7288c55d07d7ff025`, reviewed 2026-12-07. This is a source snapshot, not a claim that this commit corresponds to the latest release. Bee is a separate repository/tool from the Beego framework; its behavior should be assessed independently.

**Project scaffold (`bee new`)**

- The `new` command defines its scaffold content directly in Go string constants in `cmd/commands/new/new.go` (for example, `appconf`, `maingo`, `router`, `controllers`, `test`, and `indextpl`). It does not load those core scaffold files from an external template directory.
- The scaffold includes `main.go`, `go.mod` for module mode, `conf/app.conf`, controller/model/router/test directories, static asset directories, and a starter view.
- The command selects module or GOPATH behavior, computes the output path, and checks whether the application directory already exists. If it exists, it asks for confirmation to overwrite; declining exits.
- After confirmation, the implementation creates the directory structure and writes known scaffold files. Its shared `utils.WriteToFile` helper uses `os.Create`, which truncates an existing file. The reviewed path does not show a per-file merge or preservation strategy after the directory-level confirmation. It does not show a recursive deletion of all unknown files in the existing directory either; therefore “overwrite” should be understood as rewriting the scaffold's known paths, not as a verified clean-directory replacement.
- No force/merge option was found in the inspected `new` command implementation.

**Controller, model, view, and migration generators**

- `bee generate` dispatches subcommands such as `controller`, `model`, `view`, `migration`, `scaffold`, `appcode`, `docs`, and `routers` in `cmd/commands/generate/generate.go`.
- Controller and model templates are embedded as Go string constants in `generate/g_controllers.go` and `generate/g_model.go`. The generated controller template includes a `URLMapping` method and CRUD-shaped action stubs; a different controller template is selected when a matching model file exists. The model generator constructs a model struct from the supplied `-fields` description and emits Beego ORM helper functions.
- Controller, model, view, and migration file creation paths use `os.OpenFile` with `O_CREATE|O_EXCL`. This is create-only behavior: an existing target file causes generation to fail rather than silently truncating that file. Parent directories may be created as needed.
- The scaffold command is interactive: it asks separately whether to create the model, controller, views, migration, and whether to run the migration. This is not a single all-or-nothing transaction; partial generation is possible if a later step is declined or fails.

**Database-to-code generation and router generation**

- The `appcode` generator introspects an existing database and can emit models, controllers, and routers at levels 1–3. Its source explicitly prompts before truncating existing generated files; when a target file does not exist it creates it. This is a distinct overwrite policy from the create-only controller/model commands.
- The `routers` command scans the configured controller directory and writes generated route source to the configured router file. Its help text explicitly says that an existing router file is truncated and replaced with generated router information. This is destructive to hand-maintained content in that target file unless the user preserves it separately.
- These paths demonstrate that overwrite policy is command-specific; “Bee generator behavior” cannot be summarized as one universal rule.

**Interpretation for Forge**

1. Keep templates reviewable and versioned with the generator implementation. Embedded Go templates are simple to ship and type-adjacent, while external templates can be easier for users to customize; the trade-off needs a Forge-specific decision.
2. Use a safe default for existing files: fail with a clear path-specific error, or present an explicit preview/confirmation before replacement. Never silently truncate user-authored source.
3. Separate create-only generation from explicitly destructive regeneration. A future `--force` option should be narrow, documented, and ideally show exactly which files will be replaced.
4. Make repeated generation predictable. Bee's create-only generators are naturally non-idempotent on a second run because the files already exist; its appcode/router paths can replace existing files after prompts. Forge should define whether a second run is a no-op, a conflict, or an explicit update operation.
5. Treat a scaffold as a set of file operations with a clear failure policy. Validate the destination and planned outputs before writing; avoid leaving a half-generated project where practical.
6. Generated route files should not unexpectedly erase manually maintained registrations. Consider generated files that are clearly separated from user-owned route files, or explicit registration code that users own.

**Source files reviewed**

- [Bee `new` command and inline scaffold templates](https://github.com/beego/bee/blob/8cda2268278ea942bd4101f7288c55d07d7ff025/cmd/commands/new/new.go)
- [Bee generator command dispatch and flags](https://github.com/beego/bee/blob/8cda2268278ea942bd4101f7288c55d07d7ff025/cmd/commands/generate/generate.go)
- [Controller generator and templates](https://github.com/beego/bee/blob/8cda2268278ea942bd4101f7288c55d07d7ff025/generate/g_controllers.go)
- [Model generator and templates](https://github.com/beego/bee/blob/8cda2268278ea942bd4101f7288c55d07d7ff025/generate/g_model.go)
- [Scaffold workflow](https://github.com/beego/bee/blob/8cda2268278ea942bd4101f7288c55d07d7ff025/generate/g_scaffold.go)
- [View generator](https://github.com/beego/bee/blob/8cda2268278ea942bd4101f7288c55d07d7ff025/generate/g_views.go)
- [Database appcode generator](https://github.com/beego/bee/blob/8cda2268278ea942bd4101f7288c55d07d7ff025/generate/g_appcode.go)
- [Router generator](https://github.com/beego/bee/blob/8cda2268278ea942bd4101f7288c55d07d7ff025/generate/gen_routes.go)
- [Shared file-writing helper](https://github.com/beego/bee/blob/8cda2268278ea942bd4101f7288c55d07d7ff025/utils/utils.go)


### Beego: modular capability and persistence integration

**Evidence baseline:** Beego v2.3.10, pinned to the official repository tag and reviewed 2026-12-11. Source inspected includes `go.mod`, `client/orm/orm.go`, `client/cache/cache.go`, `client/cache/file.go`, `server/web/session/session.go`, and `core/config/config.go`. Public package documentation was used to cross-check the ORM API. The observations below describe package boundaries and initialization contracts; they do not assume that each directory is an independently versioned Go module.

**Repository/package organization verified**

- Beego's v2.0 release notes describe a structural split into four areas: `server` (including the web module), `client` (including ORM, cache, and HTTP client modules), `task` (scheduled/recurring tasks), and `core` (including validation, configuration, logging, and admin capabilities). The same release notes describe an `adapter` module to reduce v1-to-v2 migration effort.
- The v2.3.10 root `go.mod` declares one module path, `github.com/beego/beego/v2`, and a Go 1.24.2 baseline. Therefore, the four areas are repository/package organization inside the Beego v2 module, not four separately versioned modules.
- The repository's official overview lists capabilities such as ORM, session, logs, config, cache, context, admin, HTTP client, task, and i18n. This is a capability inventory, not evidence that every application imports or initializes every capability.

**ORM setup and ownership verified in source/API**

- ORM database setup is explicit: register a driver/database alias and data source, then construct an ORM instance using the registered alias. The package documentation states that the `default` alias is required for the default ORM constructor.
- Model registration is a separate step for model-based query APIs. The ORM documentation distinguishes this from raw SQL usage, where model registration is not required.
- The public API exposes `NewOrm`, `NewOrmUsingDB`, and `NewOrmWithDB`. The last accepts an existing `*sql.DB`, allowing an application to provide a database handle/pool rather than always having ORM create it from a DSN.
- The ORM uses Go's `database/sql` connection pool. The registration API exposes pool settings such as maximum open and idle connections, and `GetDB` exposes the registered `*sql.DB`.
- The ORM API has context-aware operations (for example, `BeginWithCtx`, `DoTxWithCtx`, and query/CRUD methods with `WithCtx` suffixes). The transaction API uses a distinct `TxOrmer` value; the transaction helper commits on success and rolls back when the callback returns an error or panics. A transaction-scoped ORM should not be confused with a process-wide reusable ORM object.
- Beego's ORM is a database-access abstraction with model metadata, query construction, relations, and schema-sync helpers. It is more opinionated than a thin persistence port around `database/sql`; applications adopting it accept its model/query conventions.

**Cache and session extension points verified in source**

- Cache defines a `Cache` interface whose operations accept `context.Context` and return errors where applicable. Implementations are registered by name with `cache.Register`; `cache.NewCache` resolves the named adapter, creates an instance, and calls `StartAndGC` with its configuration. The inspected registration path panics on a nil or duplicate adapter name, while an unknown name is returned as an error by `NewCache`.
- The file cache implementation shows one concrete backend implementing that interface and parsing backend-specific configuration in `StartAndGC`. This supports the observation that backend selection/configuration is separated from the consumer-facing cache contract.
- Session defines separate `Store` and `Provider` interfaces. Both expose context-aware methods; providers own session lookup, creation, regeneration, destruction, and garbage collection. Named providers are registered and selected when constructing a `Manager`.
- Configuration follows a similar adapter pattern: a `Config` interface parses a file or byte data into a `Configer`; named parsers are registered and selected through `NewConfig`.
- These registries are package-level registration maps. In the inspected code, registration is commonly performed by importing backend packages whose initialization registers the implementation. This is a convenient extension mechanism, but it introduces import/initialization coupling and should not be mistaken for explicit per-application constructor wiring.

**Interpretation for Forge**

1. **Modularity should follow capability boundaries.** Beego's server/client/task/core grouping is a useful example of separating web runtime, client integrations, recurring work, and shared infrastructure. Forge should derive package boundaries from its own dependency direction and MVP scope rather than copy Beego's names or breadth.
2. **Keep optional integrations optional.** A cache, session store, ORM, scheduler, or HTTP client should not become a mandatory dependency of the smallest Forge application. The default scaffold should not import or initialize capabilities that an application does not use.
3. **Separate capability contracts from backend implementations.** Beego's cache and session interfaces demonstrate one way to let applications select implementations behind a common contract. Forge should use such interfaces only where a real substitution boundary is valuable; avoid creating a universal abstraction merely because several adapters exist.
4. **Make registration and initialization ownership explicit.** Beego's named package registries and import-time registration are convenient, but Forge's accepted ADR-0001 favors visible application construction and ownership. If Forge offers adapter registration, document when registration occurs, duplicate-name behavior, configuration validation, and resource cleanup.
5. **Keep database pool ownership visible.** Beego's `NewOrmWithDB` demonstrates a useful escape hatch for applications that already own a `*sql.DB`. Forge's persistence design should explicitly decide who creates, configures, shares, and closes the pool; it should not hide connections inside controllers.
6. **Propagate request context through persistence.** Beego's context-aware ORM APIs reinforce that cancellation and deadlines should reach database operations. Forge's application/service contracts should pass standard `context.Context` to persistence boundaries.
7. **Treat transactions as scoped resources.** Beego's separate transaction ORM type and callback helper illustrate that transaction lifetime must be explicit and bounded. Forge should document commit/rollback behavior, error propagation, and transaction ownership before choosing an API.
8. **Do not equate ORM integration with database portability.** Beego offers a substantial ORM API and driver support, but adopting it also adopts its model metadata and query conventions. Forge should compare a focused adapter around `database/sql` with a deliberate ORM integration against the reference application's actual requirements.

These are design implications, not amendments to ADR-0001. Persistence selection, adapter contracts, and package boundaries remain open for their scheduled research and ADRs.

**Source files and official references reviewed**

- [Beego v2 release notes: package reorganization and context API changes](https://github.com/beego/beedoc/blob/master/en-US/intro/releases.md)
- [Beego v2.3.10 module manifest](https://github.com/beego/beego/blob/v2.3.10/go.mod)
- [Beego v2.3.10 ORM implementation](https://github.com/beego/beego/blob/v2.3.10/client/orm/orm.go)
- [Beego v2.3.10 cache interface and adapter registry](https://github.com/beego/beego/blob/v2.3.10/client/cache/cache.go)
- [Beego v2.3.10 file cache implementation](https://github.com/beego/beego/blob/v2.3.10/client/cache/file.go)
- [Beego v2.3.10 session provider/store contracts](https://github.com/beego/beego/blob/v2.3.10/server/web/session/session.go)
- [Beego v2.3.10 configuration adapter interface and registry](https://github.com/beego/beego/blob/v2.3.10/core/config/config.go)
- [Beego ORM v2.3.10 API reference](https://pkg.go.dev/github.com/beego/beego/v2@v2.3.10/client/orm)
- [Official ORM database registration guide](https://beegodoc.com/en-US/developing/orm/db.html)
- [Official ORM usage guide](https://github.com/beego/beedoc/blob/master/en-US/mvc/model/orm.md)

## What remains incomplete

- Buffalo core and CLI generator source reviews are recorded. Remaining Buffalo limitation: the default Genny wet-runner writer/collision and atomicity behavior was not fully verified; do not claim universal collision safety. Both Buffalo CLI repositories reviewed are archived.
- Beego router/controller/filter, Bee CLI, modular capability, ORM integration, route-conflict findings, and Beego/Bee maintenance snapshot are recorded; cross-framework maintenance review remains.
- Verify exact current versions and release/maintenance signals for every comparator.
- Gin v1.12.0 route/middleware/context/error source review is recorded in [gin-analysis.md](gin-analysis.md); Echo and Fiber source-level reviews remain.
- Inspect standard-handler interoperability and ResponseWriter behavior for the proposed dual-handler design.
- Compare validation, error handling, testing, persistence, CLI, and project-generation workflows across the remaining comparators.
- Gather developer feedback; documentation comparison alone cannot establish an unmet market need.
- Update or reject Forge differentiation hypotheses using the full evidence set.

## Evidence sources

Official documentation and package references accessed 2026-12-07; Beego v2.3.10 module, ORM, cache, session, and config source reviewed 2026-12-11; Buffalo v1.1.4 core and archived CLI source reviewed 2026-12-14; Gin v1.12.0 source reviewed 2026-12-14. Version context must be checked again before implementation decisions.

| Project / topic | Source |
|---|---|
| Buffalo documentation | https://gobuffalo.io/documentation/ |
| Buffalo directory structure | https://gobuffalo.io/documentation/getting_started/directory-structure/ |
| Beego official repository and feature overview | https://github.com/beego/beego |
| Beego v2.3.10 router/controller/filter implementation | https://github.com/beego/beego/blob/v2.3.10/server/web/router.go |
| Beego v2.3.10 route-tree implementation | https://github.com/beego/beego/blob/v2.3.10/server/web/tree.go |
| Beego v2.3.10 module manifest | https://github.com/beego/beego/blob/v2.3.10/go.mod |
| Beego v2.3.10 ORM implementation | https://github.com/beego/beego/blob/v2.3.10/client/orm/orm.go |
| Beego v2.3.10 cache adapter interface | https://github.com/beego/beego/blob/v2.3.10/client/cache/cache.go |
| Beego v2.3.10 session interfaces | https://github.com/beego/beego/blob/v2.3.10/server/web/session/session.go |
| Beego v2.3.10 config adapter interface | https://github.com/beego/beego/blob/v2.3.10/core/config/config.go |
| Beego ORM v2.3.10 API | https://pkg.go.dev/github.com/beego/beego/v2@v2.3.10/client/orm |
| Beego v2.3.10 API reference | https://pkg.go.dev/github.com/beego/beego/v2@v2.3.10/server/web |
| Beego release history | https://github.com/beego/beego/releases |
| Bee CLI repository and releases | https://github.com/beego/bee; https://github.com/beego/bee/releases |
| Beego routing and AutoRouter behavior | https://github.com/beego/beedoc/blob/master/en-US/mvc/controller/router.md |
| Gin routing | https://gin-gonic.com/en/docs/routing/ |
| Gin middleware | https://gin-gonic.com/en/docs/middleware/ |
| Gin request context/cancellation | https://gin-gonic.com/en/docs/server-config/context/ |
| Echo documentation | https://echo.labstack.com/docs |
| Echo context | https://echo.labstack.com/guide/context/ |
| Echo middleware | https://echo.labstack.com/cookbook/middleware/ |
| Fiber v3 adaptor | https://docs.gofiber.io/middleware/adaptor/ |
| Go net/http package | https://pkg.go.dev/net/http |

## Research tasks

- Complete any remaining Buffalo generator writer verification if needed; otherwise retain the documented limitation and proceed to Gin.
- Complete cross-framework maintenance/release-health synthesis; Beego and Bee point-in-time maintenance snapshots plus source reviews are recorded.
- Compare Gin, Echo, Fiber, and `net/http` for routing/middleware ergonomics and compatibility.
- Inspect release activity and maintenance health using repositories and release history.
- Gather feedback from potential users before expanding scope.

## Decision gate

Do not finalize public positioning or claim a unique market gap until the comparator matrix, maintenance review, and user validation are complete. Research findings inform ADRs; they do not silently override accepted decisions.


### Buffalo CLI generator findings (source review, 2026-12-14)

The Buffalo CLI source review is now recorded in [buffalo-analysis.md](buffalo-analysis.md). The CLI repository `gobuffalo/cli` is archived. Source verifies that `buffalo new --force` removes the entire target application directory with `os.RemoveAll` (except in dry-run mode); project templates are embedded and composed from modular Genny generators. Action generation supports dry-run and optional templates, creates action/test files, and edits existing `actions/app.go` route registrations with duplicate-string checks. Destroy operations prompt by category unless `--yes` is used and perform sequential deletion. The default Genny wet-runner's complete collision/atomic-write behavior was not verified, so no universal overwrite-safety claim is made.

**Forge implications (research recommendations only):** create-only defaults, explicit destructive scope, dry-run previews, deterministic generated-file ownership/merge rules, deletion previews, and defined partial-failure behavior. These do not change ADR-0001 or accept ADR-0002.


### Gin v1.12.0 source review (2026-12-14)

The detailed source review is recorded in [gin-analysis.md](gin-analysis.md). Verified characteristics include explicit method/path routes, route groups with inherited middleware, separate method radix trees, registration-time panic on duplicate method/path and incompatible wildcard structures, inspectable route metadata, a native `func(*gin.Context)` handler chain, `Next`/`Abort` control flow, `http.Handler` interoperability, pooled request contexts, standard request-context delegation, and context-local error accumulation rather than returned handler errors. The release page identifies v1.12.0 (2026-02-28) as latest at review time; its changelog shows active feature, fix, security/dependency and CI work. The v1.12.0 module declares Go 1.25.0.

**Forge implications (research recommendations only):** route conflict checks and inspectable routes, explicit middleware semantics, standard `context.Context` at service boundaries, request-context lifetime discipline, and a deliberate error boundary. No ADR changed.
