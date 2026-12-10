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