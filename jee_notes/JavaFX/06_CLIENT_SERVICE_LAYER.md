# Client-Side Service Layer Design

In enterprise desktop applications, **Client-Side Service Layer Design** prevents slow **network calls to a Java EE backend** from freezing the **single-threaded JavaFX** Application Thread. By isolating **remote communication inside JavaFX concurrency abstractions**, your UI stays responsive while FXML controllers remain clean, modular and easy to test.

# Core Concepts

## Defining Task and Service in JavaFX

JavaFX enforces a single-threaded UI rule:

All scene graph mutations must run on the **JavaFX Application Thread**, while blocking I/O and remote Java EE calls must run on background worker threads. The `javafx.concurrent` package provides two core classes to manage this boundary safely:

1. `javafx.concurrent.Task`: Represents a one-shot background unit of work that implements `Runnable` and `Future`. You override `call()` to execute **blocking logic on a background thread**, and use helper methods like `updateProgress()` or `updateMessage()` to **safely publish state** back to the UI thread. Because a `Task` transitions terminally to `SUCCEEDED`, `FAILED` or `CANCELLED`, it cannot be restarted once completed.

2. `javafx.concurrent.Service`: Acts as a **reusable factory and lifecycle manager** for `Task` instances. You override `createTask()` to instantiate a fresh `Task` on demand, allowing the UI to call `start()`, `cancel()` or `restart()` repeatedly across multiple user interactions while binding to consistent observable properties (`valueProperty()`, `runningProperty()` and `exceptionProperty()`).

| Feature  | `Task` | `Service`  |
| :---  | :---  | :---  |
| **Execution Lifespan** | Single-use: cannot be restarted | Reusable; creates a new `Task` per run | 
| **Core Method to Override** | `call()` | `createTask()` | 
| **Primary Use Case** | One-off startup initialization | Repeated user-triggered backend requests | 
| **State & Property Binding** | Bound to one execution instance | Persists across restarts for stable UI binding | 

![img](../images/JavaFX_background_tasks.png)

A **User Event** on the JavaFX application thread initiates work on a **Task background thread**, which sends the **Network request** to the **Remote Server** and processes the response off-thread before **marshaling** (JSON<->POJO) the final **Udate UI** step back onto the application thread.

# Architecting a Decoupled Client-Side Service Layer

Placing JAX-RS client code, JSON deserialization and thread management directly inside an FXML controller tightly couples presentation logic to backend transport details. A well-designed client-side service layer introduces a dedicated boundary between the UI and Java EE endpoints:

1. **Encapsulate Transport & DTO Mapping**: Dedicated client service classes (such as `OrderService` extending `Service`) wrap **HTTP/JAX-RS** calls and convert backend payloads into client-ready domain models inside `call()`.

2. **Expose Declarative Observable State**: Instead of pushing UI updates from background threads, the service layer exposes **read-only JavaFX properties** (`valueProperty()`, `runningProperty()`, `messageProperty()`, `exceptionProperty()`). Controllers bind UI controls directly to these properties.

3. **Centralize Lifecycle & Error Policies**: Cancellation tokens, retry triggers(`restart()`), and **transport-level exception translation** live in the service layer, leaving controllers responsible solely for user gestures and visual feedback.