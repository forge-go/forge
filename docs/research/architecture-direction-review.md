# Architecture Direction Review: Handler API and Application Styles

**Status:** Preliminary synthesis of the 2026-12-07 design discussion  
**Purpose:** Connect framework research observations to Forge's proposed handler and application-organization model.  
**Decision authority:** [ADR-0002](../architecture/adr/0002-handler-api-and-application-styles.md) is proposed; ADR-0001 remains the accepted baseline.

## 1. Executive summary

The discussion converged on a direction with two deliberately separate choices:

1. **HTTP runtime:** keep Go's standard `net/http`.
2. **Developer-facing handler API:** explore a convenient native Forge context handler while preserving standard `http.Handler` interoperability.

These are not contradictory. A framework can provide a higher-level handler API while adapting it to the standard HTTP server contract.

The application architecture should remain flexible. Functional handlers, struct-based controllers, and feature-oriented organization should share the same routing and middleware foundation. MVC and resource conventions are optional productivity tools, not requirements.

This is a design proposal, not proof that Forge has implemented or uniquely differentiated these capabilities.

## 2. The key distinction: runtime versus handler ergonomics

A common design mistake is to treat the HTTP engine and the handler API as one inseparable decision.

```mermaid
flowchart TB
    subgraph Runtime["Runtime foundation"]
      NetHTTP["Go net/http"]
      FastHTTP["fasthttp"]
    end
    subgraph API["Handler developer experience"]
      Standard["http.Handler"]
      ContextAPI["Framework context handler"]
    end
    NetHTTP --> Standard
    NetHTTP --> ContextAPI
    FastHTTP --> ContextAPI
    Note["Runtime choice and handler API choice are separate dimensions"]
    Runtime --> Note
    API --> Note
```

Examples observed in the comparator documentation:
- Standard Go provides `http.Handler` with `ServeHTTP(http.ResponseWriter, *http.Request)`.
- Gin and Echo expose framework context handlers while operating in the net/http ecosystem.
- Fiber v3 exposes its own context API on a fasthttp runtime and documents adapters for net/http interoperability.

**Forge implication:** preserve net/http as the foundation while evaluating a context-based native handler. Do not assume adopting Fiber-like ergonomics requires adopting fasthttp.

## 3. Framework comparison: relevant lessons, not rankings

| Framework | Documented shape relevant to this review | Useful lesson for Forge | Caution / remaining work |
|---|---|---|---|
| Buffalo | Integrated project structure, action/controller organization, generators and optional full-stack components | Conventions and scaffolding can make a new project navigable and productive | Full-stack defaults can be broader than an API-first project needs; inspect current release/maintenance status |
| Beego | MVC/full-stack conventions, modules, explicit and automatic routing modes | Predictable organization and modular capabilities are useful | Automatic discovery/reflection trade-offs and current version behavior need deeper verification |
| Gin | `*gin.Context` handlers, route groups, middleware chain | Context helpers and scoped middleware are productive | Compare exact adapter and response lifecycle requirements; do not rely on headline benchmark claims |
| Echo | `*echo.Context` handlers, context helpers and middleware | A closer reference for context-based ergonomics on net/http | Verify exact current version/API and standard handler integration |
| Fiber v3 | `fiber.Ctx` handlers, fasthttp runtime, net/http adaptor | Good example of Express-like ergonomics and deliberate interoperability | Adapter semantics and costs are not identical to native net/http execution |
| net/http | `http.Handler`, `http.Request`, `http.ResponseWriter`, request context | Stable, composable baseline and ecosystem compatibility | More low-level response and error plumbing is left to application code |

This matrix intentionally limits itself to documented observations relevant to the current design. It is not a complete feature matrix, maturity ranking, or performance comparison.

## 4. Why support two handler styles?

### Native Forge handler

Candidate signature:

```go
type HandlerFunc func(*Context) error
```

It offers:
- Route parameter and query helpers.
- JSON and other response helpers.
- A returned-error convention.
- A request-scoped framework context.

### Standard Go handler

Existing Go handlers use:

```go
type Handler interface {
    ServeHTTP(ResponseWriter, *Request)
}
```

They offer:
- Direct compatibility with Go middleware and libraries.
- Standard request and response semantics.
- No returned error; the handler writes its response and returns.

These contracts are not interchangeable. The router may adapt both, but the framework must not imply that a standard handler's errors can be caught through a return value it does not have.

### Shared pipeline

```mermaid
flowchart LR
    Request[HTTP request] --> Router[Forge router]
    Router --> Middleware[Shared middleware]
    Middleware --> Select{Registered handler}
    Select -->|Forge| Native["func(*forge.Context) error"]
    Select -->|Standard| Standard["http.Handler"]
    Native --> ForgeResult[Result or error]
    ForgeResult --> ErrorPolicy[Central error policy]
    Standard --> Writes[Handler writes response]
    ErrorPolicy --> Response[HTTP response]
    Writes --> Response
```

The adapter must preserve relevant ResponseWriter capabilities. Wrapping a ResponseWriter can affect optional interfaces such as `http.Flusher`, `http.Hijacker`, and behavior exposed through `http.ResponseController`. This needs contract tests, not assumptions.

## 5. Application architecture should be optional

Forge should not force MVC to get a consistent request pipeline.

| Style | Example | Appropriate when |
|---|---|---|
| Functional | `func ShowUser(*forge.Context) error` | Endpoint is small and dependencies can be composed simply |
| Struct controller | `func (c *UserController) Show(*forge.Context) error` | Several related actions share injected dependencies |
| Feature-oriented | `internal/users` owns routes and behavior | Teams organize around business capabilities |
| Standard handler | `http.HandlerFunc` | Reusing existing Go code or integrating a library |

All native styles use the same handler contract; standard handlers use the interoperability adapter.

A struct controller registered once may serve concurrent requests. Its fields should contain stable dependencies, not request-specific mutable data. Constructor injection and application-owned composition keep construction visible.

## 6. Proposed new-project experience

The selected scaffold direction is **minimal but convention-ready**:

```mermaid
flowchart TD
    Command["forge new inventory-api"] --> Scaffold["Generate small runnable project"]
    Scaffold --> Entry["cmd/server"]
    Scaffold --> App["Application composition"]
    Scaffold --> Routes["Explicit route registration"]
    Scaffold --> Example["One small example vertical slice"]
    Scaffold --> Tests["Runnable tests"]
    Scaffold --> Guide["README and next steps"]
    Example --> Optional["Optional generators add controllers, handlers, or resources later"]
```

The scaffold should teach one coherent path without requiring every application to retain every generated example file. Generated output must be deterministic, reviewable, and safe to regenerate.

## 7. Dependency ownership

The application, not a runtime Forge container, should construct repositories, services, and controller instances.

```mermaid
flowchart TB
    Main["Application composition root"] --> Repo["Concrete repository adapter"]
    Main --> Service["Application service"]
    Main --> Controller["Controller or handler dependencies"]
    Repo -. "implements" .-> Port["Application-owned repository contract"]
    Service --> Port
    Controller --> Service
    Router["Forge router"] --> Controller
```

For a database change, the application chooses and wires a different adapter. The service contract remains stable only if the replacement adapter preserves the same behavior and semantics. Avoid promising a universal relational/document database abstraction without evidence.

## 8. Error handling boundary

The proposed returned-error flow applies to native Forge handlers:

```mermaid
sequenceDiagram
    participant Handler as Native Forge handler
    participant Service as Application service
    participant Boundary as Forge error boundary
    participant Writer as HTTP response

    Handler->>Service: Execute operation
    Service-->>Handler: Result or application error
    alt No error
      Handler->>Writer: Write successful response
    else Error before response commitment
      Handler-->>Boundary: Return error
      Boundary->>Boundary: Map known error to safe HTTP response
      Boundary->>Writer: Write error response
    else Response already committed
      Handler-->>Boundary: Return error
      Boundary->>Boundary: Record/report; do not write a second response
    end
```

A standard `http.Handler` has no error return and owns response writing. Error normalization for standard handlers is therefore a different concern (for example, middleware or application-level response conventions), not the same returned-error mechanism.

## 9. Correct documentation and decision sequence

```mermaid
flowchart TD
    Vision["Project vision<br/>and target users"] --> Principles["Go-first design<br/>principles"]
    Principles --> Research["Framework and<br/>user research"]
    Research --> Proposal["Proposed<br/>ADR-0002"]
    Proposal --> Review["Review alternatives,<br/>risks and verification"]
    Review -->|Accepted| ADR["Accepted ADR<br/>and API contract"]
    Review -->|Needs evidence| Research
    ADR --> Architecture["Update architecture<br/>overview and diagrams"]
    Architecture --> Plan["Update roadmap and<br/>implementation tickets"]
    Plan --> Implementation["Implement with tests<br/>and reference app"]
    Implementation --> Evidence["Review operational<br/>and user evidence"]
    Evidence --> Research
```

The documents have different roles:
1. Vision states the problem and intended users.
2. Principles state durable constraints.
3. Research records external evidence and uncertainties.
4. A proposed ADR evaluates alternatives and asks for a decision.
5. An accepted ADR records the decision and consequences.
6. Architecture documents explain the resulting system and runtime behavior.
7. The roadmap schedules implementation and acceptance evidence.

Do not treat a conversational preference or illustrative code snippet as an accepted public API until the proposal has been reviewed and accepted.

## 10. Open questions

- Exact native handler type and route registration overloads.
- Whether the concrete Context exposes Request/Writer directly or through methods.
- Route parameters for adapted standard handlers.
- Middleware signature, ordering, short-circuit, and error behavior.
- ResponseWriter optional interfaces, streaming, flushing, hijacking, and unwrapping.
- Response commitment tracking and centralized error policy.
- Panic recovery responsibility.
- Context lifetime and safe use of request-scoped values.
- Exact scaffold files and generator ownership rules.
- Maintenance/release review and user validation for the full framework set.

## 11. Sources and access date

Official documentation accessed 2026-12-07:

- Go net/http: https://pkg.go.dev/net/http
- Gin routing: https://gin-gonic.com/en/docs/routing/
- Gin middleware: https://gin-gonic.com/en/docs/middleware/
- Gin request context/cancellation: https://gin-gonic.com/en/docs/server-config/context/
- Echo context: https://echo.labstack.com/guide/context/
- Echo middleware: https://echo.labstack.com/cookbook/middleware/
- Fiber v3 adaptor: https://docs.gofiber.io/middleware/adaptor/
- Buffalo directory structure: https://gobuffalo.io/documentation/getting_started/directory-structure/
- Buffalo documentation: https://gobuffalo.io/documentation/
- Beego documentation entry point: https://beego.wiki/

The Beego source set and several comparator dimensions remain to be inspected in more depth. See [framework-landscape.md](framework-landscape.md) for the full research status and acceptance gaps.

## 12. Related documents

- [Framework landscape research](framework-landscape.md)
- [ADR-0002: Handler API and application styles (proposed)](../architecture/adr/0002-handler-api-and-application-styles.md)
- [Architecture overview](../architecture/overview.md)
- [Go-first design principles](../vision/design-principles.md)
