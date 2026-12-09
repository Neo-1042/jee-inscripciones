# Spring Boot and Servlets Overview

Goal: turn raw HTTP traffic into modular, testable and maintainable backend services. This can be achieved with the servlets foundation, dependency injection and the MVC design.

# Core Concepts

## Servlets, Dependency Injection and Spring Boot Annotations

Enterprise Java web backends rely on three foundational mechanisms to accept network requests and organize server code:

1. **Servlets and `DispatcherServlet`**:

A Java (Jakarta) Servlet is a server-side component managed by a **Servlet Container** (e.g. Apache Tomcat) that processes HTTP requests across a managed lifecycle:
    - `init()`
    - `service() ---> doGet(), doPost()`
    - `destroy()`

Incoming traffic first passes through any configured **Servlet Filter** before reaching the servlet. Rather than requiring you to write and register dozens of individual servlets in `web.xml`, Spring Boot configures a single front controller - the `DispatcherServlet` - inside the **Spring MVC Container** to route every incoming HTTP request.

2. **Dependency Injection**:

Instead of classes instantiating their own collaborators with `new`, the **Spring Container** (via *Inversion of Control*) creates, configures and injects managed objects ("beans") at runtime. **Constructor injection** is the standard best practice because it guarantees required dependencies are non-null and makes classes straightforward to unit-test without starting a server.

3. **Core Spring Boot Annotations**:

Annotations replace verbose XML configuration by declaring component roles and HTTP routing directly on Java classes:

- `@SpringBootApplication`: Combines `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan` to start the embedded Servlet Container and initialize the Spring Container.

- `@RestController`: Marks a web-layer bean inside the Spring MVC Container (combining `@Controller` and `@ResponseBody` so return values **serialize directly to JSON or XML**).

- `@Service` and `@Repository`: Register business-logic beans and data-access beans inside the Spring Container.

- `@GetMapping` and `@PostMapping`: Bind specific HTTP methods and URL paths to handler methods on a controller.

In general, a user request will travel the following path:

Client request -> Servlet Filter -> Servlet Container -> Dispatcher Servlet \subset Spring MVC Container.

The Controller will call the Service, not the other way around, thus enforcing a clean one-way layering.

| MVC Layer  |  Spring Boot Component | Primary Responsability | Strict Boundary |
| :---  | :---  | :---  | :---  |
| Controller | `@RestController` | Maps HTTP routes and validates inputs | No SQL queries or core business rules |
| Model (Logic) | `@Service`  | Executes domain workflows and transactions | No `HttpServletRequest` or HTTP status logic |
| Model (Data) | `@Repository` | Persists and retrieves entities from storage  | No presentation formatting or routing |
| View/Front Router | `DispatcherServlet` | Dispatches requests and serializes JSON views | Configured automatically by Spring Boot |

# Examples

Let us trace how a live HTTP request travels through containers, and then by refactoring a poorly structured endpoint into clean layers by putting these elements together:
- Dependency Injection
- Request routing/dispatching
- MVC separation

## E1] Trace an HTTP Request Through the Servlet and Spring Containers

Trace what happens inside a Spring Boot backend when a JavaFX client sends `GET /api/orders/42` to retrieve an order summary.

1. Intercept the request in the **Servlet Container**

Embedded Tomcat receives the TCP connection, converts it into an `HttpServletRequest`, runs any registered `Servlet Filter` (such as authentication or logging), and passes the request to the `DispatcherServlet.service()` pipeline.

2. Resolve the handler in the **Spring MVC Container**

`DispatcherServlet` inspects its handler mappings, matches `GET /api/orders/42` to a `@GetMapping("/{id}")` method on `OrderController` and binds 42 to the method's `@PathVariable Long id` parameter.

3. Delegate **business logic** to an **injected Service bean**

`OrderController` invokes `orderService.findOrderSummary(42L)` on the `OrderService` instance provided via constructor dependency injection, which in turn, queries `OrderRepository`.

4. Serialize the Model and return the HTTP response

`OrderService` returns an `OrderSummaryDTO` to `OrderController`. Because the class is annotated with `@RestController`, `DispatcherServlet` serializes the **DTO to JSON** and writes an HTTP `200 OK` response back through the Servlet Container.

# E2] Refactor a Tighly Coupled Controller into Layered MVC

Suppose a developer puts database access and discount math directly inside `ProductController` using `new ProductRepository()`. Refactor it to follow dependency injection and MVC separation.

1. Isolate persistence in a Repository bean

Annotate `ProductRepository` with `@Repository` so the Spring Container manages its lifecycle and db connections instead of instantiating it manuallly with `new`.

2. Move business rules into a Service bean

Create `ProductService` annotated with `@Service`, inject `ProductRepository` through its constructor and move all discount and pricing calculations into a `calculateFinalPrice(Long id)` method.

3. Inject the Service into the RestController

Update `ProductController` (`@RestController`) to accept `ProductService` via constructor injection, removing all direct references to `ProductRepository` and manual object instantiation.

4. Keep the Controller method focused on HTTP translation

Have the `@GetMapping` method simply call `productService.calculateFinalPrice(id)` and return `ResponseEntity.ok(dto);`, preserving strict one-way dependencies from Controller -> Service -> Repository.