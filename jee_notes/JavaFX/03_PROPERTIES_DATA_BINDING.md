# JavaFX Properties and Data Binding

In enterprise desktop applications integrating JavaFX frontends with Java EE backends, keeping user interface controls synchronized with domain models can quickly turn into a tangle of manual event listeners. **JavaFX Properties and Data Binding** solve this by wrapping state in observable objects that automatically propagate updates between your data layer and UI components. Mastering these abstractions eliminates boilerplate synchronization code and establishes a clean separation between presentation and business logic.

# Core Concepts

## ObservableValue, Property and ChangeListener

Standard JavaBeans fields hold raw values without notifying external code when those values change. JavaFX replaces passive fields with an **observable property hierarchy** under `javafx.beans`:

- `ObservableValue<T>`: A read-only wrapper around a value of type `T` that allows **observers** to read its current state via `getValue()` and **subscribe to updates**. It exposes **state changes** without granting callers permission to mutate the underlying value.

- `Property<T>`: A writable subinterface extending both `ObservableValue<T>` and `WritableValue<T>`. Concrete classes such as `SimpleStringProperty`, `SimpleDoubleProperty` and `SimpleObjectProperty<T>` let you read (`get()`), modify (`set()`), and **bind values directly to other observables**.

- `ChangeListener<T>`: A functional interface registered via `addListener(...)` that executes its `changed(observable, oldValue, newValue)` callback eagerly whenever the observed value changes. (By contrast, `InvalidationListener` fires lazily when a value becomes invalid without immediately forcing recalculation)

| Interface | Role  | Key Methods  | Mutability |
| :---  | :---  | :---  | :---  |
| `ObservableValue<T>` | Exposes a value for observation  | `getValue()`, `addListener(...)` | Read-only |
| `Property<T>` | Stores, mutates and binds state | `get()`, `set()`, `bind()`, `bindBidirectional()` | Read and write |
| `ChangeListener<T>` | Reacts to concrete value transitions | `changed(obs, oldVal, newVal)` | Callback observer |

# Unidirectional and Bidirectional Data Binding

Data binding links properties declaratively so updates flow automatically wihtout writing manual `ChangeListener` callbacks:

- **Unidirectional Binding** (`bind`): Connects a writable target `Property<T>` to a read-only or writable source `ObservableValue` (`target.bind(source)`). Updates flow strictly in one direction **from source to target**, and calling `set()` directly on a unidirectionally bound target throws a `RuntimeException`. Use unidirectional bindings for derived or read-only UI elements, such as status `Label`.

- **Bidirectional Binding** (`bindDirectional`): Connects two writable `Property<T>` instances of the same type (`propA.bindBidirectional(propB)`). Modifying either property immediately updates the other and neither property is locked from direct `set()` calls. Use bidirectional bindings for **interactive input controls**, such as binding a `TextField` to an **editable field** on a domain model.

Let's connect JavaFX UI controls to domain data models.

## Example 1. Observing Domain Model State with Property and ChangeListener

Define a `LoanApplicationModel` whose **status property** notifies a listener whenever a backend service updates the decision state.

1. **Declare JavaFX properties in the domain model**

Wrap mutable model fields in concrete property classes like `SimpleStringProperty` and expose standard property accessor methods so UI layers can **observe** or **bind** to them.

```java
public class LoanApplicationModel {

    private final StringProperty status = new SimpleStringProperty("PENDING");

    public String getStatus() {
        return status.get();
    }

    public void setStatus(String value) {
        status.setValue();
    }

    public StringProperty statusProperty() {
        return status;
    }
}
```

2. **Attach a ChangeListener to react to transitions**

Register a lambda `ChangeListener` on `statusProperty()` to inspect both the previous and updated values whenever `setStatus(...)` is called.

```java
LoanApplicationModel model = new LoanApplicationModel();

model.statusProperty().addListener((obs, oldStatus, newStatus) -> {
    System.out.println("Status changed from: " + oldStatus + " to " + newStatus);
});

model.setStatus("APPROVED"); // Triggers listener output
```

## Example 2: Connecting UI Controls with Unidirectional and Bidirectional Bindings

Synchronize an editable `TextField` and a read-only confirmation `Label` with a `CustomerModel` **without writing event handlers**.

1. **Create the domain model and UI controls**

Instantiate a `CustomerModel` holding a `SimpleStringProperty` alongside a `TextField` for user input and a `Label` for live preview display.

```java
CustomerModel customer = new CustomerModel(); // Exposes fullNameProperty()
TextField nameInput = new TextField();
Label previewLabel = new Label();
```

2. **Bind the TextField bidirectionally to the model**

Use `bindBidirectional` so typing into `nameInput` updates `customer.fullNameProperty()` and updating the model programmatically updates the `TextField`.

```java
nameInput.textProperty().bindBidirectional(customer.fullNameProperty());
```

3. **Bind the Label unidirectionally to the model**

Use `bind` on `previewLabel.textProperty()` so the label always mirrors the model's `fullNameProperty()` while preventing direct mutation of the label text.

```java
previewLabel.textProperty().bind(customer.fullNameProperty());
customer.setFullName("Johny Cash"); // Updates both TextField and Label
```

<u>Quiz Notes</u>:

- `Property<T>` extends `ObservableValue<T>` to add write access and binding capabilities, whereas `ObservableValue<T>` only supports reading and observing via `getValue()` and `addListener()`. `Property<T>` extends both `ObservableValue<T>` and `WritableValue<T>` to support `set()` and `bind()`.

- `ChangeListener` defines `changed(ObservableValue obs, T oldValue, T newValue);`, giving handlers access to the source and both values.

- A JavaFX form displays an editable `TextField` for a customer's email address and a read-only `Label`showing the active email in a summary header. Which binding strategy fits best?  
Bind the `TextField` bidirectionally to the model's `emailProperty` and bind the Label unidirectionally to the model's `labelProperty`.

- If the application code tries to call `statusLabel.setText("Ready")` while `statusLabel.textProperty()` is unidirectionally bound to `model.statusProperty()`, a RuntimeException will be thrown because a bound property cannot be set directly.

- `Property.bind` accepts an `ObservableValue` parameter, whereas `Property.bindBidirectional` requires a `Property` parameter because unidirectional binding only reads and observes the source, whereas bidirectional binding must also write updates back to the peer.