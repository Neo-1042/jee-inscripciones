# RESTful Client Integration and HTTP Communication

Modern desktop applications built with JavaFX rarely connect directly to a database; instead, they rely on **RESTful client integration and HTTP communication** to exchange data with backend services such as Spring Boot or Jakarta EE. Mastering **non-blocking HTTP calls** and **structured JSON data models** keeps the user interface responsive while maintaining a clean separation between client presentation and server-side business logic.

# Core Concepts

## Java HttpClient Architecture and Asynchronous Requests

Introduced in Java 11 under the `java.net.http` package, `HttpClient` is the standard built-in API for sending HTTP/1.1 and HTTP/2 requests without third-party HTTP libraries. In a desktop UI framework like JavaFX, network operations must run off the main UI thread so window rendering and user input never freeze.

- `HTTPClient`: A reusable, thread-safe client instance configured via `HttpClient.newBuilder()` (supporting timeouts, redirect policies and HTTP version selection).

- `HttpRequest`: An immutable request definition specifying the target `URI`, HTTP method (`GET`, `POST`, `PUT`, `DELETE`), headers and optional request body (`BodyPublishers`).

- `HttpResponse`: The returned wrapper containing the HTTP status code, response headers and parsed body (`BodyHandlers`).

- **Asynchronous Execution** (`sendAsync`): Dispatches the request on a background executor and returns a `CompletableFuture`, allowing you to chain transformations (`thenApply`, `thenAccept`) and safely marshal (POJO -> JSON) UI updates back onto the JavaFX Application Thread using `Platform.runLater()`.

Every network round-trip follows this cycle: the client initiates communication sending a structured HTTP request to the server, which processes the operation and returns an HTTP response with a status code (`200 OK`) and payload.

## JSON Serialization and Deserialization Models

RESTful APIs in Spring Boot and Jakarta EE typically exchange data formatted as JSON. Rather than parsing raw JSON strings manually, Java applications map JSON structures directly to strongly typed DTOs. 

- **Data Transfer Objects**: Immutable Java `record` types (or standard POJOs) that mirror the exact field names and types of the backend API contract.

- **Serialization**: Converting POJO -> JSON (Marshal) before transmitting it inside an HTTP `POST` or `PUT` request body.

- **Deserialization**: Parsing an incoming JSON response body back into a POJO or collection so the client can inspect fields with compile-time type safety.

- **Mapping Libraries**: tools that automate conversion between Java `record` instances and JSON text (e.g. Jackson `ObjectMapper` or Jakarta JSON Binding `Jsonb`).

