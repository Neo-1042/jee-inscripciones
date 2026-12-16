# Client-Side Service Layer Design

In enterprise desktop applications, **Client-Side Service Layer Design** prevents slow **network calls to a Java EE backend** from freezing the **single-threaded JavaFX** Application Thread. By isolating **remote communication inside JavaFX concurrency abstractions**, your UI stays responsive while FXML controllers remain clean, modular and easy to test.

# Core Concepts

## Defining Task and Service in JavaFX

JavaFX enforces a single-threaded UI rule:

All scene graph mutations must run on the **JavaFX Application Thread**, while blocking I/O and **remote Java EE calls** must run on **background worker threads**. The `javafx.concurrent` package provides two core classes to manage this boundary safely:

1. `javafx.concurrent.Task`: Represents a one-shot background unit of work that implements `Runnable` and `Future`. You override `call()` to execute **blocking logic on a background thread**, and use helper methods like `updateProgress()` or `updateMessage()` to **safely publish state** back to the UI thread. Because a `Task` transitions terminally to `SUCCEEDED`, `FAILED` or `CANCELLED`, it cannot be restarted once completed.

2. `javafx.concurrent.Service`: Acts as a **reusable factory and lifecycle manager** for `Task` instances. You override `createTask()` to instantiate a fresh `Task` on demand, allowing the UI to call `start()`, `cancel()` or `restart()` repeatedly **across multiple user interactions** while binding to consistent and observable properties (such as `valueProperty()`, `runningProperty()` and `exceptionProperty()`).

| Feature  | `Task` | `Service`  |
| :---  | :---  | :---  |
| **Execution Lifespan** | Single-use: cannot be restarted | Reusable; creates a new `Task` per run | 
| **Core Method to Override** | `call()` | `createTask()` | 
| **Primary Use Case** | One-off startup initialization | Repeated user-triggered backend requests | 
| **State & Property Binding** | Bound to one execution instance | Persists across restarts for stable UI binding | 

![img](../images/JavaFX_background_tasks.png)

A **User Event** on the JavaFX application thread initiates work on a **Task background thread**, which sends the **Network request** to the **Remote Server** and processes the response off-thread before **marshaling** (POJO -> JSON) the final **Udate UI** step back onto the application thread.

# Architecting a Decoupled Client-Side Service Layer

Placing **JAX-RS = Jakarta RESTful Web Services** client code, JSON deserialization and thread management directly inside an FXML controller tightly couples presentation logic to backend transport details. A well-designed client-side service layer introduces a dedicated boundary between the UI and Java EE endpoints:

1. **Encapsulate Transport & DTO Mapping**: Dedicated client service classes (such as `OrderService` extending `Service`) wrap **HTTP/JAX-RS** calls and convert backend payloads into client-ready domain models inside `call()`.

2. **Expose Declarative Observable State**: Instead of pushing UI updates from background threads, the service layer exposes **read-only JavaFX properties** (`valueProperty()`, `runningProperty()`, `messageProperty()`, `exceptionProperty()`). Controllers bind UI controls directly to these properties.

3. **Centralize Lifecycle & Error Policies**: Cancellation tokens, retry triggers(`restart()`), and **transport-level exception translation** live in the service layer, leaving controllers responsible solely for user gestures and visual feedback.

**<u>Note on JAX-RS</u>**: **Jakarta RESTful Web Services** allow you to subsititute "low-level" boilerplate code that handles HTTP by making use of simple annotations that are added to POJOs.

```java
// REMINDER: Java imports are not recursive:
import jakarta.ws.rs.*;
// Hence, these imports are necessary:
import jakarta.ws.rs.core.MediaType;
import jakarta.ws.rs.core.Response;

// Base URL path for all endpoints in this class
@Path("/users")
public class UserResource {

    // GET /users/{id}
    @GET
    @Path("/{id}")
    @Produces(MediaType.APPLICATION_JSON)
    public Response getUser(@PathParam("id") int id) {

        // Simulating a JSON response
        String jsonResponse = "{\"id\": " + id + ", \"name\": \"Bob\"}";

        return Response.ok(jsonResponse).build();
    }

    // POST /users
    @POST
    @Consumes(MediaType.APPLICATION_JSON)
    @Produces(MediaType.APPLICATION_JSON)
    public Response createUser(String userPayload) {

        // In a real app, JAX-RS automatically maps JSON to a User object
        String createdResponse = "{\"status\": \"created\", \"data\": " + userPayload + "}";
        
        return Response.status(Response.Status.CREATED)
                       .entity(createdResponse)
                       .build();
    }

    // When @Produces + @Consumes are paired with a JSON library (such as Jackson or JSON-B), you can use a custom User Java class instead of raw String variables.

    // "Response" gives you full control over the HTTP status code (like 200 OK or 201 Created).
}
```

# FXML Examples

Let us build a reusable `Service` for a Java EE REST endpoint and wiring an FXML controller to it via **property bindings**.

## E1] Creating a Reusable Service for a Java EE Endpoint

Design a `CustomerService` class that fetches a list of `Customer` records from a Java EE JAX-RS endpoints without blocking the UI thread.

1. **Extend the JavaFX Service Class**

Subclass `Service` parameterized with the expected return type (`List<Customer>`) and inject the base endpoint URL or REST client dependency via the constructor.

```java
public class CustomerService extends Service<List<Customer>> {

    private final CustomerRestClient restClient;

    public CustomerService(CustomerRestClient restClient) {
        this.restClient = restClient;
    }
}
```

2. **Override createTask() for Reusable Execution**

Implement `createTask()` to return a fresh `Task` instance every time the service is started or restarted.

```java
@Override
protected Task<List<Customer>> createTask() {

    return new Task<>() {
        @Override
        protected List<Customer> call() throws Exception {
            updateMessage("Fetching customers from server...");
            if (isCancelled()) {
                return Collections.emptyList();
            }
            List<Customer> customers = restClient.fetchAllCustomers();
            updateProgress(1,1);
            return customers;
        }
    };
}
```

3. **Keep Background Logic Pure Inside call()**

Ensure `call()` never references `Node`, `Stage` or controller fields. Any status updates must go through `updateMessage()` or `updateProgress()`, which marshal values (POJO -> JSON) safely onto the JavaFX Application Thread.

4. **Configure Execution Thread Pool (optional)**

By default, `Service` runs tasks on a **daemon thread pool**, ensuring background network threads never prevent the JVM from exiting when the user closes the primary window. 

## E2] Wiring an FXML Controller to the Service Layer

Connect `CustomerController` to `CustomerService` so clicking a Refresh button disables duplicate clicks, displays a spinner and populates a `TableView` declaratively.

1. **Bind UI Controls to Service Properties**

In the controller's `initialize()` method, bind the `ProgressIndicator` visibility and `Button` disabled state directly to `customerService.runningProperty()`.

```java
spinner.visibleProperty().bind(customerService.runningProperty());
refreshButton.disableProperty().bind(customerService.runningProperty());
```

2. **Handle Success and Failure Callbacks on the FX Thread**

Register `setOnSucceeded` and `setOnFailed` handlers on `customerService`. Both callbacks execute automatically on the JavaFX Application Thread, making it safe to update scene graph nodes.

```java
customerService.setOnSucceeded(event -> {
    customerTable.getItems().setAll(customerService.getValue());
    statusLabel.setText("Loaded " + customerService.getValue().size() + " records");
});

customerService.setOnFailed(event -> {
    Throwable error = customerService.getException();
    statusLabel.setText("Load failed: " + error.getMessage());
});
```

3. **Trigger Execution via restart() on User Action**

In the button's `@FXML` action handler, invoke `customerService.restart()`. Calling `restart()` safely cancels any in-flight request, resets service properties and launches a newly created `Task`.

```java
@FXML
private void onRefreshClicked() {
    customerService.restart();
}
```

4. **Cancel In-Flight Requests on View Teardown**

When navigating away from the view or closing the window, call `customerService.cancel()` so abandoned background network responses do not trigger unnecessary UI updates. 

<u>Quiz Notes</u>:

- `Task` cannot be rerun, while `Service` overrides `createTask()` to support repeated executions.

- JavaFX invokes `call()` on a background thread, so **blocking I/O does not freeze the UI**.

- To keep the `ProgressIndicator` visible only while a client-side Service is fetching data from the backend, the FXML Controller should bind `spinner.visibleProperty()` directly to `service.runningProperty()`.

- The main architectural benefit of **encapsulating JAX-RS calls** inside a dedicated client-side Service class instead of writing inline Task anonymous classes inside an FXML controller is that it decouples UI presentation logic from transport/serialization details and provides a single reusable object whose properties controllers can bind to once.

- When a developer creates a single Task instance as a field in a controller and invokes `new Thread(myTask).start()` every time the user clicks "Refresh", the second thread executes, but `myTask.call()` does not run again because a Task is a single-use FutureTask whose state is already terminal (SUCCEEDED, FAILED or CANCELLED).
`Service.restart()` is required.