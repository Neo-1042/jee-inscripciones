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

When a user triggers an `ActionEvent`, JavaFX routes that event through the Scene Graph in two phases, before and after reaching the target control. An event travels downward in this way:

`Stage` ---> `Scene` ---> `RootNode` ---> `ParentNode` ---> `TargetNode`

during the **Event Dispatching (Capturing)**, then it travels back upward during **Event Handling (Bubbling)** to execute matching `EventHandler` listeners.

![Event Dispatching and Bubbling](../images/JavaFX_EventHandler.png) *JavaFX event dispatching and bubbling. Made with Google AI*

# Anonymous Inner Classes vs Lambda Expressions

Before Java 8, developers implemented `EventHandler` or `Callback` inline using **anonymous inner classes**. While functional, anonymous inner classes require repeating the interface name, generic type parameter and method signature for every listener (Personally, I think this is better), cluttering UI controller classes that orchestrate multiple Java EE service calls.

Lambda expressions provide a compact syntax:  
```java
(parameters) -> {
    statements;
}
```
that implements the single abstract method directly:
```java
// 1] Anonymous inner class approach
submitButton.setOnAction(new EventHandler<ActionEvent>() {
    @Override
    public void handle(ActionEvent event) {
        orderFacade.submirOrder(currentOrder);
    }
});

// 2] Lambda expression approach
submitButton.setOnAction(event -> orderFacade.submitOrder(currentOrder));
```

## Deeper Differences: abstract inner class vs lambda expr

Beyond shorter syntax, anonymous inner classes and lambda expressions differ in how they compile and resolve scope inside a JavaFX controller:

| Aspect   |  Anonymous Inner Class   |   Lambda Expression  |
| :---     | :---    |   :---   |
| Syntax | Full class instantiation and method header  | Parameter list, arrow token and body |
| Meaning of `this` | Refers to the inner listener object | Refers to the enclosing JavaFX Controller |
| Compiled Bytecode | Emits a separate `Controller$1.class` file | Uses `invokeddynamic` with no extra `.class` file. |
| Local Variable Access | Captures only `final` or effectively final variables | Captures only `final` or effectively final classes |

Let's work examples where UI controls trigger backend service actions.

### E1] Refactoring an Anonymous Inner Class Handler to a Lambda

Refactor a JavaFX `Button` listener that validates input and calls a Java EE session bean from an anonymous inner class into a lambda expression:

```java
// Original code
syncButton.setOnAction(new EventHandler<ActionEvent>() {
    @Override
    public void handle(ActionEvent event) {
        this.logEvent(event); // Compilation error: logEvent belongs to the controller
        inventoryService.synchronize();
    }
});
```

1. **Verify the Target Functional Interface**

Confirm that `syncButton.setOnAction(...)` accepts `EventHandler<ActionEvent>`, which declares a single abstract method (SAM) `void handle(ActionEvent event);`.

2. **Replace Class Boilerplate with Lambda Syntax**

Remove `new EventHandler<ActionEvent>()`, `@Override` and `public void handle`, leaving the inferred parameter `event` followed by the `->` operator.

3. **Align Controller Scope References**

Keep `this.logEvent(event)` inside the lambda body (unlike an anonymous inner class, `this` in a lambda resolves directly to the JavaFX enclosing controller instance).

```java
// Code Refactor to Lambda (Java 8)
syncButton.setOnAction((event) -> {
    this.logEvent(event);
    inventoryService.synchronize();
});
```

### E2] Combining CallBack and ActionEvent Lambdas in a UI Controller

Configure a `TableColumn` using a `Callback` cell value factory and attach an `ActionEvent` lambda to a refresh button that reloads records from a Java EE backend.

```java
public class InvoiceController {

    private TableColumn<Invoice, String> statusColumn;
    private Button refreshButton;
    private InvoiceServiceClient invoiceClient;

    public void initialize() {
        // Bind Callback and ActionEvent handlers here
    }
}
```

1. **Implement Callback for the TableColumn Factory**

Pass a lambda matching `Callback<CellDataFeatures<Invoice,String>, ObservableValue<String>>` to `setCellValueFactory` so each cell returns its observable status property. *Note: I did not understand this at all. Maybe when I write the actual code, I'll get it.*

2. **Wire the ActionEvent Lambda on the Refresh Button**

Attach `event -> refreshInvoices()` via `setOnAction` so clicking the button fetches updated DTOs from `invoiceClient`.

3. **Inspect or Consume the Event When Necessary**

Call `event.getSource()` if sharing one handler across multiple buttones, or invoke `event.consume()` to stop the `ActionEvent` from bubbling further up the Scene Graph.

```java
public void initialize() {

    statusColumn.setCellValueFactory(cellData -> cellData.getValue().statusProperty());

    refreshButton.setOnAction(event -> {
        refreshInvoices();
        event.consume();
    });
}
```

<u>Quiz Notes</u>:

- A functional interface is a perfect candidate for lambda expressions since it has a Single Abstract Method (SAM), allowing the compiler to match a lambda expression's signature unambiguously.

- When should you use `javafx.util.Callback` instead of `javafx.event.EventHandler` in a JavaFX UI?  
When a JavaFX control needs your code to accept an input object and return a computed value, such as a TableView cell factory. Callback defines `R call(P param)` with a non-void return type, making it ideal for **factories** and **value extractors**.

- Inside a JavaFX controller method, you declare a local counter variable and attempt to increment it inside a button's lambda ActionEvent handler. Why does the compiler reject this code?  
Local variables referenced inside a lambda expression must be final or effectively final. Because a lambda captures local variables by value and may execute later on the JavaFX Application Thread, mutating a local primitive or reference violates the effectively final rule.