# Rails Philosophy: Conventions, Workflow, and Go Adaptation

**Status:** Research synthesis; recommendations are proposals, not new accepted decisions  
**Reviewed:** 2026-12-14  
**Rails documentation baseline:** Rails Guides 8.1.4.1  
**Rails source baseline:** `rails/rails` tag `v8.1.4.1` (tag object resolves to `40179933e3c89626291a29b6e1a7f9b726d55e19`)  
**Access date:** 2026-12-14  
**Scope:** Application structure, routing, controllers/actions, middleware and request lifecycle, generators, configuration, testing, and migrations.

## 1. Purpose and evidence rules

Forge is Rails-inspired, not a Ruby-on-Rails port. This document records Rails behavior as evidence, then evaluates which developer-experience ideas transfer to Go.

The labels below are intentional:

- **Fact** — behavior or guidance stated in the Rails 8.1.4.1 Guides or visible in the pinned Rails source.
- **Interpretation** — why that behavior is useful or costly.
- **Forge recommendation** — a proposed adaptation, subject to the linked ADR's status and review.
- **Not decided** — an open question; this document does not silently make an architecture decision.

The Rails Guides currently identify themselves as version 8.1.4.1. Source references below are pinned to the matching `v8.1.4.1` tag. This is a bounded review of the named areas, not a claim that every Rails subsystem or every line of source has been audited.

## 2. Executive findings

Rails' strongest transferable idea is not a particular Ruby API. It is the **coherent application workflow**: a predictable structure, conventions connecting routes/controllers/models/tests, generators that create related artifacts together, centralized configuration, and first-class commands to inspect and test the application.

The parts Forge should adapt are those that reduce repeated decisions while leaving Go code visible and ordinary:

1. Predictable project layout and naming.
2. Resource-oriented route declarations with explicit customization.
3. A small set of conventional controller actions as an optional scaffold.
4. Middleware composition with visible ordering and lifecycle.
5. Generators that create a coherent, testable vertical slice and preview their changes.
6. Environment-aware configuration with documented precedence.
7. Tests generated alongside code and route behavior that can be inspected.
8. Migration history as a deliberate persistence capability, not a mandatory abstraction over every database.

Rails also demonstrates approaches that should not be copied blindly: Ruby constant autoloading/reloading, implicit runtime discovery, globally available framework conveniences, assumptions that every application is MVC + relational Active Record + server-rendered views, and a large integrated component surface as a required baseline.

## 3. Application structure and conventions

### Facts

- The Getting Started guide describes a conventional application layout: `app/` for application code, `config/` for routes/database/other configuration, `db/` for schema and migrations, `test/` for tests, `bin/` for application commands, and `lib/` for extended modules.
- The guide presents a request path in which a route maps to a controller action, the controller performs work and prepares data, and a view renders the result.
- Rails conventions connect naming and location. For example, resource names, plural controller names, route declarations, and generated files are designed to work together without each relationship being configured manually.

### Interpretation

A predictable layout reduces the cost of joining an unfamiliar project. Conventions become valuable when they compose across the whole workflow—not when they merely impose folder names. The trade-off is that convention-heavy systems can make unusual application structures harder to express or debug if the convention is hidden or mandatory.

### Forge recommendation

- Provide a small, documented default layout that can be understood by reading ordinary Go packages.
- Keep application composition and route registration explicit and statically discoverable.
- Allow feature-oriented organization; do not require a Rails-like `app/` tree or a single global MVC structure.
- Make generators create a coherent example without forcing the application to retain unused generated layers.

**Decision links:** ADR-0001 (explicit generated registration and conventions with explicit routes); ADR-0002 (proposed flexible application styles and minimal, convention-ready scaffold).

## 4. Routing and resource conventions

### Facts

- Rails routes pair an HTTP method and path with a controller/action (or another Rack endpoint).
- `resources :products` expands to conventional resource routes. The documented conventional actions are `index`, `show`, `new`, `edit`, `create`, `update`, and `destroy`; PUT and PATCH both map to update.
- Resource declarations can restrict actions with options such as `only:` and `except:`.
- Rails generates named path/URL helpers from named routes.
- `bin/rails routes` and the development routes page expose the registered routes, including names, verbs, paths, and destinations. Rails documents that output follows route declaration order.
- Rails supports nested resources, namespaces, scopes, constraints, and mounting Rack endpoints. The routing guide cautions that splitting a small/medium route set across many files can make routes harder to discover.

### Interpretation

Resource conventions eliminate repetitive route declarations and provide a shared vocabulary for CRUD operations. The inspectability command is as important as the shorthand: developers can see what the shorthand actually registered. Explicit route customization is necessary because real APIs do not always fit CRUD.

Nested resources and generated helpers are useful but can create deep route structures and a large implicit API surface. A framework should not assume every resource supports every action.

### Forge recommendation

- Keep explicit route declarations as the foundation.
- Offer resource route generation only where the action set is selected and inspectable.
- Make generated routes deterministic, listable, and testable.
- Detect duplicate and ambiguous route registrations rather than relying on accidental precedence.
- Never infer authorization from the existence of a resource route; sensitive actions require explicit application registration and authorization.
- Avoid deep automatic nesting as a default.
- Defer named route helper generation until a concrete Go API and maintenance story justify it.

**Decision links:** ADR-0001 (accepted: resource conventions plus explicit routes, deterministic precedence, conflict detection, and no implicit sensitive routes); future router/API ADR if route naming, nesting, or helper generation is proposed.

## 5. Controllers and actions

### Facts

- Rails controllers are Ruby classes; public instance methods are actions. Rails instantiates a controller for the matched request and invokes the corresponding action.
- The Action Controller guide describes seven conventional resource actions: `index`, `show`, `new`, `edit`, `create`, `update`, and `destroy`.
- The guide recommends keeping non-action helper methods private/protected because public methods can be callable as actions.
- Controllers commonly receive input, coordinate model work, and render or redirect. Rails also provides controller callbacks and request/response/session-related helpers.
- Strong Parameters are part of Rails' documented approach to filtering which request parameters may be used for mass assignment.

### Interpretation

A small conventional action vocabulary makes generated code and route conventions predictable. The Ruby public-method/action relationship is convenient within Rails but is not a safe default for Go: exported methods, reflection, and route exposure should not become an implicit security boundary.

Controllers can also become overloaded if business rules, persistence, validation, authorization, and response formatting all accumulate in one place.

### Forge recommendation

- Treat resource actions as optional scaffolding vocabulary, not a mandatory controller base class.
- Register handlers/routes explicitly; do not expose methods merely because they are exported or present on a struct.
- Keep dependencies constructor-injected and stable across concurrent requests.
- Keep request parsing/validation and HTTP response concerns at the boundary; put reusable business operations in application services/use cases where appropriate.
- Make authorization explicit. Generated handlers must not imply that a route is safe to expose.
- Prefer typed request DTOs and explicit validation over implicit mass assignment.

**Decision links:** ADR-0001 (explicit registration, explicit dependencies, sensitive-route protection); ADR-0002 (proposed functional handlers, struct controllers, and feature-oriented organization through a shared pipeline); future validation/authorization ADRs.

## 6. Middleware and request lifecycle

### Facts

- Rails applications run through Rack. The configuration guide documents a default middleware stack and configuration hooks to add, insert, swap, or delete middleware.
- Middleware wraps an application endpoint and can perform work before and after calling the next component.
- Rails' default middleware stack is assembled from application configuration and enabled components. The pinned source shows conditional inclusion of middleware such as host authorization, SSL handling, static-file serving, and other request infrastructure.
- Rails also supports controller-level middleware with action inclusion/exclusion rules; the pinned Action Controller source builds an action-specific stack.
- Rails initialization includes ordered hooks and initializers. The configuration guide documents initialization events and explains that middleware is built during application initialization.

### Interpretation

Middleware gives cross-cutting behavior a consistent place in the request pipeline. Ordering is observable behavior: security, request identity, logging, sessions, routing, and error handling can behave differently depending on where middleware runs. A flexible stack is powerful, but hidden defaults and opaque ordering can make debugging difficult.

Controller/action-specific middleware adds flexibility but also creates another layer of execution rules that users must understand.

### Forge recommendation

- Use Go's standard `net/http` handler composition as the runtime foundation.
- Define middleware ordering and short-circuit semantics explicitly and expose the effective stack for inspection.
- Keep the default middleware set small, secure, and documented.
- Add middleware through explicit application composition; avoid implicit component discovery.
- Defer action-specific middleware until real use cases justify its extra execution model.
- Test ordering, short-circuit behavior, request context propagation, response commitment, and standard handler compatibility.

**Decision links:** ADR-0001 (net/http foundation and explicit lifecycle); ADR-0002 (proposed shared handler/middleware pipeline and compatibility contract); future middleware contract ADR if ordering/API semantics require a standalone decision.

## 7. Generators and application scaffolding

### Facts

- Rails generators create boilerplate and can be listed and inspected with `bin/rails generate`.
- The generator guide documents `--pretend` to show intended changes without writing files, `--force` to overwrite existing files, and `--skip` to skip existing files.
- The scaffold generator can create a model, migration, controller, views, routes, and a test suite as a coordinated set.
- Applications can customize built-in generators and templates through configuration and application-local templates.
- Application templates can customize a newly generated application and can run follow-up commands/hooks.
- The pinned Rails generator source tracks generated files; generator actions are implemented through the Thor actions layer.

### Interpretation

The key Rails lesson is that a generator should create a coherent workflow, not isolated boilerplate. Previewing changes and allowing customization are strong usability features. At the same time, overwrite modes are consequential: a force option can replace user work. Rails' available flags are not proof that every generator operation is universally non-destructive or transactional.

### Forge recommendation

- Build generators only after the underlying application conventions and public APIs stabilize.
- Start with a minimal runnable application and one vertical slice.
- Provide a preview/dry-run mode and explicit conflict reporting.
- Distinguish framework-owned/generated files from user-owned files; never silently overwrite user code.
- Make output deterministic, formatted, reviewable, and safe to re-run.
- Keep custom templates/hooks as a later extension point rather than an initial requirement.
- Test generators against existing-file collisions, partial failures, repeat runs, and version upgrades.

**Decision links:** ADR-0001 (accepted explicit generated registration and safe regeneration requirements); ADR-0002 (proposed minimal, convention-ready scaffold); future CLI/generator ADRs for file ownership, conflict resolution, and extension points.

## 8. Configuration and initialization

### Facts

- Rails documents four common places for initialization code: `config/application.rb`, environment-specific configuration files, initializers, and after-initializers.
- Application and environment configuration is applied during boot; Rails exposes ordered initialization events and initializers.
- The configuration guide documents configuration of framework components and middleware, generator choices, database settings, and environment-specific behavior.
- The Rails source builds the middleware stack as part of application initialization.

### Interpretation

Centralized configuration and predictable boot ordering help operators and developers understand how an application is assembled. But Rails' broad global configuration surface is tied to its integrated Ruby runtime and component model. Copying that surface into Go would risk global mutable state and hidden behavior.

### Forge recommendation

- Define explicit configuration structs with documented defaults and validation.
- Document precedence (for example, defaults, config file, environment, explicit overrides) before implementation.
- Parse and validate configuration at startup; avoid scattered environment reads during request handling.
- Make initialization order and resource ownership visible in the application composition root.
- Avoid global mutable configuration and implicit package-level initialization.

**Decision links:** ADR-0001 (explicit dependencies, lifecycle, clear configuration precedence); future configuration/boot lifecycle ADR if precedence or extension hooks become non-trivial.

## 9. Testing as part of the application workflow

### Facts

- Rails creates a `test/` directory when an application is generated.
- The testing guide describes model, controller, integration, and system tests, fixtures, and shared test setup.
- Rails generators can create tests alongside controllers, models, and other artifacts.
- The routing guide documents route assertions for both recognition and generation, including `assert_generates`, `assert_recognizes`, and `assert_routing`.

### Interpretation

Testing is integrated into the framework's default workflow rather than left as a later optional task. Generated tests provide a starting point and make the intended behavior discoverable. The test taxonomy reflects Rails' MVC and browser-oriented application model; Forge should not reproduce the same categories if Go's standard testing model offers a clearer fit.

### Forge recommendation

- Generate tests with generated application code.
- Use Go's standard `testing` package and `net/http/httptest` as the baseline.
- Provide route tests that verify both registration/recognition and resulting handler behavior.
- Test generated output, middleware order, lifecycle, error handling, and standard `http.Handler` interoperability.
- Keep database/integration tests separate from fast unit and HTTP contract tests; make external infrastructure requirements explicit.

**Decision links:** ADR-0001 (testability and replaceable dependencies); ADR-0002 (proposed shared handler pipeline and contract tests); future testing strategy ADR only if a framework-specific test harness is justified.

## 10. Migrations and persistence conventions

### Facts

- Rails' Getting Started guide places schema state and migrations in `db/`.
- Active Record Migrations provide a Ruby DSL to evolve relational database schemas over time.
- The migration API supports reversible `change` operations where possible and explicit `up`/`down` methods for operations that cannot be inferred as reversible; Rails documents irreversible migration errors.
- Rails' configuration supports database URLs and adapters, and the Active Record initialization process establishes a database connection for the current environment.

### Interpretation

Versioned schema changes and a repeatable migration history are useful operational conventions for relational persistence. Rails' Active Record model is deeply integrated with its ORM, relational schema, model lifecycle, and application initialization. It should not be assumed to generalize cleanly to document databases or to justify a universal persistence abstraction.

### Forge recommendation

- Treat migrations as a persistence-specific capability with an explicit adapter/tooling decision.
- Keep the initial persistence decision open; do not select PostgreSQL or MongoDB based only on Rails precedent.
- If relational migrations are adopted, require ordered, reviewable, repeatable migrations and explicit handling of irreversible operations.
- Do not automatically run production schema changes as an invisible side effect of server startup.
- Document transaction and locking behavior per supported database rather than claiming identical semantics across adapters.

**Decision links:** ADR-0001 explicitly leaves persistence and ORM undecided; future persistence ADR must evaluate migration ownership, adapter semantics, deployment workflow, rollback/forward-fix policy, and database-specific limitations.

## 11. Useful, adaptable, and unsuitable conventions

| Rails convention or behavior | Classification for Forge | Reason |
|---|---|---|
| Predictable project structure | **Useful** | Lowers navigation and onboarding cost when the structure stays small and conventional. |
| Naming conventions connecting routes, handlers, and generated files | **Useful** | Reduces repetitive configuration when mapping remains inspectable. |
| Resource route shorthand | **Useful with constraints** | Saves boilerplate; action selection, conflict detection, and authorization remain explicit. |
| Route inspection command | **Useful** | Makes generated behavior visible and debuggable. |
| Conventional resource action vocabulary | **Adaptable** | Useful for scaffolding; should not dictate all handler or domain design. |
| Middleware composition and ordered lifecycle | **Useful** | Cross-cutting behavior needs a consistent, testable pipeline. |
| Generators creating related code and tests together | **Useful** | Creates a working path rather than disconnected files. |
| Generator preview and conflict controls | **Useful** | Protects user work and makes generated changes reviewable. |
| Environment-specific configuration | **Useful with explicit precedence** | Supports deployment environments; avoid global mutable config and hidden reads. |
| Generated route helper methods | **Defer / evaluate** | Helpful in Rails views; value and type-safety trade-offs in Go are not yet established. |
| Deeply nested resource routes | **Usually unsuitable as a default** | Can create long paths and tight coupling between parent/child resources. |
| Public controller methods implicitly becoming actions | **Unsuitable** | Exported methods must not become an implicit route/security surface. |
| Runtime package scanning/autoloading/reloading | **Unsuitable for Forge's baseline** | Conflicts with Go-first explicit registration and static discoverability. |
| Mandatory MVC and server-rendered views | **Unsuitable as a requirement** | Forge targets Go applications that may be APIs, services, or feature-oriented systems. |
| Mandatory Active Record-style ORM and relational assumptions | **Unsuitable as a universal rule** | Persistence is open and document/relational semantics differ. |
| Large integrated component stack enabled by default | **Unsuitable for the initial core** | Adds dependencies and operational behavior before the application needs them. |
| Implicit database migrations during server startup | **Unsuitable as a default** | Production schema changes need explicit deployment ownership and failure handling. |

## 12. Traceability to Forge decisions

| Research finding | Forge recommendation | Decision record | Status |
|---|---|---|---|
| Rails conventions reduce repeated configuration when they compose across the workflow | Offer conventions, retain explicit overrides | [ADR-0001](../architecture/adr/0001-core-architecture.md) | Accepted |
| Rails resource routes provide CRUD shorthand but must remain inspectable | Resource conventions plus explicit routes, conflict detection, no automatic sensitive routes | [ADR-0001](../architecture/adr/0001-core-architecture.md) | Accepted |
| Rails generators create related artifacts and tests | Explicit deterministic generated registration; safe regeneration | [ADR-0001](../architecture/adr/0001-core-architecture.md) | Accepted |
| Rails supports multiple application layers/styles, but Rails MVC is not universal | Functional handlers, struct controllers, feature-oriented organization | [ADR-0002](../architecture/adr/0002-handler-api-and-application-styles.md) | Proposed |
| Rails has an ordered middleware/request pipeline | Shared Forge handler pipeline with explicit ordering and net/http compatibility | [ADR-0002](../architecture/adr/0002-handler-api-and-application-styles.md) | Proposed |
| Rails integrates testing and scaffolding | Generate tests and verify the common request pipeline | ADR-0001 and ADR-0002 | Baseline/proposed |
| Rails Active Record migrations are relational and framework-integrated | Evaluate persistence/migration ownership independently | Future persistence ADR | Open |
| Rails has broad centralized configuration and initialization hooks | Explicit config, precedence, startup composition, resource lifecycle | ADR-0001 | Accepted constraints; detailed API open |

This table is traceability, not a claim that Rails alone caused the existing decisions. ADR-0001 predates this completed research document; the findings provide supporting comparison and identify areas requiring future decisions.

## 13. Research limitations and open questions

- This review is scoped to the areas listed in the header; it is not a complete audit of Active Record internals, Active Support, Active Job, Action Cable, Action Mailer, engines, security controls, or every generator.
- The Rails Guides describe intended user-facing behavior. Source references validate selected implementation structures, not every documented behavior.
- The suitability of route helper generation, a Go generator extension API, and persistence tooling requires Forge-specific prototypes or user validation.
- No benchmark or user study is included. This document makes no performance or market differentiation claim.
- The recommendations do not change accepted ADRs. Changes to accepted architecture require a separate proposal.

## 14. Official references

All references below were accessed on **2026-12-14**. Documentation baseline is Rails Guides 8.1.4.1. Source links are pinned to Rails tag `v8.1.4.1`.

### Official Rails Guides

- [Rails Guides 8.1.4.1 — guide index](https://guides.rubyonrails.org/)
- [Getting Started with Rails](https://guides.rubyonrails.org/getting_started.html) — project structure, request journey, routes, controllers, generators.
- [Rails Routing from the Outside In](https://guides.rubyonrails.org/routing.html) — resource routes, helpers, inspection, route assertions, route file organization.
- [Action Controller Overview](https://guides.rubyonrails.org/action_controller_overview.html) — controller/action lifecycle, callbacks, parameters, request/response.
- [Rails Generators & Templates](https://guides.rubyonrails.org/generators.html) — generator discovery, pretend/force/skip, scaffold, customization, templates.
- [Configuring Rails Applications](https://guides.rubyonrails.org/configuring.html) — configuration locations, initialization, middleware, generator configuration, database configuration.
- [Testing Rails Applications](https://guides.rubyonrails.org/testing.html) — test layout, test types, fixtures, system tests.
- [Active Record Migrations](https://guides.rubyonrails.org/active_record_migrations.html) — migration DSL, schema evolution, reversibility.
- [The Rails Command Line](https://guides.rubyonrails.org/command_line.html) — application and generator commands.

### Pinned Rails source

Repository: [rails/rails](https://github.com/rails/rails/tree/v8.1.4.1)  
Tag: `v8.1.4.1`  
Tag object SHA: `40179933e3c89626291a29b6e1a7f9b726d55e19`

- [Routing mapper](https://github.com/rails/rails/blob/v8.1.4.1/actionpack/lib/action_dispatch/routing/mapper.rb) — route DSL implementation.
- [Action Controller metal](https://github.com/rails/rails/blob/v8.1.4.1/actionpack/lib/action_controller/metal.rb) — controller middleware stack and action-specific construction.
- [Default middleware stack](https://github.com/rails/rails/blob/v8.1.4.1/railties/lib/rails/application/default_middleware_stack.rb) — default middleware assembly.
- [Application configuration](https://github.com/rails/rails/blob/v8.1.4.1/railties/lib/rails/application/configuration.rb) — configuration surface.
- [Named generator base](https://github.com/rails/rails/blob/v8.1.4.1/railties/lib/rails/generators/named_base.rb) — generator naming and generated-file tracking.
- [Active Record migration](https://github.com/rails/rails/blob/v8.1.4.1/activerecord/lib/active_record/migration.rb) — migration behavior and reversibility.

## 15. Related Forge documents and work

- [Go-first design principles](../vision/design-principles.md)
- [Core architecture ADR-0001](../architecture/adr/0001-core-architecture.md)
- [Handler API and application styles ADR-0002 (proposed)](../architecture/adr/0002-handler-api-and-application-styles.md)
- [Architecture direction review](architecture-direction-review.md)
- [Framework landscape](framework-landscape.md)
- [Issue #2 — Rails architecture and developer conventions](https://github.com/forge-go/forge/issues/2)
