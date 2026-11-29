# Callback Interfaces and Lambda Event Handling

In enterprise desktop clients build with **Callback interfaces and Lambda Event Handling**, every button click, every menu selection or form submission initiates communication between the JavaFX user interface and the underlying Java EE services. Mastering **functional interfaces** and concise lambda syntax replaces verbose boilerplate with readable, maintanable event wiring that keeps presentation logic cleanly decooupled from business operations.

## Core Concepts

### Functional Interfaces, Callback and EventHandler

A **functional interface** in Java is an interface that declares exactly one abstract method, often referred to as a **SAM** = **Single Abstract Method** interface and optionally annotated with `@FunctionalInterface`. Because the interface defines only a single contract, Java can **infer the target method signature** automatically when you supply a **lambda expression** or **method reference**.

JavaFX heavily relies on two core functional interfaces to wire user interactions and dynamic control behavior:

1. `EventHandler` (`javafx.event.EventHandler`): defines `void handle(T event)` to react to user or system events without returning a value. When bound to a control via `setOnAction(...)`, it processes an `ActionEvent`, which represents a primary component action such as clicking a `Button`, selecting a `MenuItem`, or pressing Enter in a `TextField`.

2. `Callback` (`javafx.util.Callback`): Defines `R call(P param)` to accept a parameter of type `P` and return a computed result of type `R`. JavaFX uses `Callback` when a control delegates object creation or data extraction to your code, such as `TableView` cell value factories, `ListView` cell factories, or `Dialog` result converters.

```java
@FunctionalInterface
public interface EventHandler <T extends Event> extends EventListener {
    void handle(T event);
}

@FunctionalInterface
public interface Callback<P, R> {
    R call(P param);
}

```