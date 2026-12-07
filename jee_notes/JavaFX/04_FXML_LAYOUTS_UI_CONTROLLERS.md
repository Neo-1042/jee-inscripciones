# FXML Layouts and UI Controllers

It's important to separate declarative user interface markup from application logic in JavaFX clients. In a Java EE architecture, keeping layout definitions isolated from controller classes prevents UI code from tangling with **remote service calls** (such as **JAX-RS** or **EJB clients**), making screens easier to maintain, style with CSS, and test independently.

# Core Concepts

## Declarative FXML Markup Structure

**FXML** is an XML-based markup language that **describes a JavaFX scene graph** without writing imperative Java instantiation code. Each XML element maps directly to a **JavaFX class** and XML attributes map to **bean properties** on that class.

- **XML Namespaces**: Every FXML document declares the default JavaFX package namespace (`xmlns="[http://javafx.com/javafx/21](http://javafx.com/javafx/21)"`) alongside the **FXML processing namespace** (`xmlns:fx="[http://javafx.com/fxml/1](http://javafx.com/fxml/1)"`), which enables special `fx:` attributes.

- **Controller Association**: (`fx_controller`): Placed on the root layout container (such as `VBox`, `BorderPane` or `GridPane`), `fx:controller` specifies the fully qualified class name of the **Java controller** responsible for managing that view.

- **Node Identification** (`fx:id`): Assigning an `fx:id` to a control gives it a unique identifier within the FXML namespace so the controller can reference and **mutate that node at runtime**.

- **Project Separation**: Standard Maven and Gradle JavaFX builds store `*.fxml` layouts and `*.css` stylesheets under `src/main/resources`, while keeping `App.java` and controller classes under `src/main/java`.

`src/main/resources/com/example/scene.fxml, style.css, ...`

# Controller Binding and the `@FXML` Injection Mechanism

JavaFX implements a **MVC** structure where the `*.fxml` acts as the View, your domain/service layer acts as the Model (the same as the backend's M), and a plain Java class acts as the Controller. At runtime, `FXMLLoader` parses the XML tree, instantiates the **controller** class, and wires them together through **reflection**.

- **Field Injection** (`@FXML`): When a field name in the controller matches an `fx:id` attribute in the FXML file, `FXMLLoader` injects the instantiated UI control into that field. Marking fields `private` with `@FXML` preserves encapsulation while granting `FXMLLoader` reflective write access.

- **Event Handler Binding**: **Interactive controls** bind events in markup using a `#` prefix. For example, `onAction=#handleSave` on a `Button` invokes the `@FXML`-annotated `handleSave()` method in the controller when clicked.

- **Initialization Lifecycle**:
    1. `FXMLLoader` runs the controller constructor.
    2. `FXMLLoader` injects all `@FXML` fields.
    3. `FXMLLoader` calls the controller's `@FXML private void initialize()` method.

Any setup that reads or configures injected UI nodes must happen inside `initialize()`, never in the constructor.

# Worked Examples

Let us apply declarative FXML markup and `@FXML` injection to build a login screen and wire it to a backend service client.

## E1] Wiring a Login Form with FXML and @FXML Injection

Create a login view (`login.xml`) and its controller (`LoginController.java`) to validate user input and trigger authentication.

1. **Define the FXML Layour and Controller Link**

Create `src/main/resources/com/example/login.fxml` with a `VBox` root, bind `fx:controller` to `com.example.LoginController`, assign `fx:id` values to interactive nodes, and attach `onAction="#handleLogin"` to the submit button.

File = `src/main/resources/com/example/login.fxml`

```xml
<?xml version="1.0" encoding "UTF-8"?>
<?import javafx.scene.control.Button?>
<?import javafx.scene.control.Label?>
<?import javafx.scene.control.PasswordField?>
<?import javafx.scene.control.TextField?>
<?import javafx.scene.layout.VBox?>

<!-- VBox root node-->
<VBox spacing="10" xmlns="http://javafx.com/javafx/21"
    xmlns:fx="http://javafx.com/fxml/1"
    fx:controller="com.example.LoginController">
    <TextField fx:id="usernameField" promptText="Username" />
    <PasswordField fx:id="passwordField" promptText="Username" />
    <Button fx:id="loginButton" text="Sign In" onAction="#handleLogin" />
    <Label fx:id="statusLabel" />
</VBox>
```

2. **Declare Matching @FXML Fields in the Controller**

In `LoginController.java`, declare `private` fields annotated with `@FXML` whose names match the exact `fx:id` attributes in `login.fxml`.

```java
package com.example;

import javafx.event.ActionEvent;
import javafx.fxml.FXML;
import javafx.scene.control.Button;
import javafx.scene.control.Label;
import javafx.scene.control.PasswordField;
import javafx.scene.control.TextField;

public class LoginController {

    @FXML
    private TextField usernameField;

    @FXML
    private PasswordField passwordField;

    @FXML
    private Button loginButton;

    @FXML
    private Label statusLabel;
}
```

3. **Initialize Controls and Implement the Action Handler**

Add an `@FXML private void initialize()` method for post-injection UI configuration, then implement `handleLogin` to respond to button clicks.

```java
@FXML
private void initialize() {
    loginButton.disableProperty().bind(
        usernameField.textProperty().isEmpty()
            .or(passwwordField.textProperty().isEmpty())
    );
}

@FXML
private void handleLogin(ActionEvent event) {
    String user = usernameField.getText().trim();
    statusLabel.setText("Authenticating " + user + "...");
}
```

## E2] Loading the FXML View with a Controller Factory

In a JavaFX client integrated with Java EE services, controllers often need **constructor-injected service proxies**. Configure `FXMLLoader` with a controller factory before calling `load()`.

1. **Point `FXMLLoader` using the classpath URL of `login.fxml` inside `src/main/resources`**.

```java
FXMLLoader loader = new FXMLLoader(
    getClass().getResource("/com/example/login.fxml")
);
```

2. **Register a Custom Controller Factory**

Supply a lambda to `setControllerFactory` so `FXMLLoader` constructs `LoginController` with a shared `AuthServiceClient` instead of invoking a no-argument constructor.

```java
AuthServiceClient authClient = new AuthServiceClient("https://api.example.com");
loader.setControllerFactory(controllerClass -> {
    if(controllerClass == LoginController.class) {
        return new LoginController(authClient);
    }
    try {
        return controllerClass.getDeclaredConstructor().newInstance();
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
});
```

3. **Load the Scene Graph onto the Primary Stage**

Call `loader.load()` to parse the XML, inject all `@FXML` fields, execute `initialize()` and display the resulting scene graph:

```java
Parent root = loader.load();
primaryStage.setScene(new Scene(root, 360, 240));
primaryStage.setTitle("Enterprise Client Login");
primaryStage.show();
```

<u>Quiz Notes:</u>

- The attribute `fx:controller` specifies the fully qualified class name of the controller that FXMLLoader instatiates and binds to the FXML document.

- `@FXML private String name;` grants reflective access to the `FXMLLoader` to inject the matching `fx:id` node into a **non-public** field.

- `FXMLLoader` injects @FXML fields only after the controller constructor finishes executing. Post-injection, setup belongs to the `initialize()` method.

- In order to link the controller class to a submit order button, the following method signature must be binded:

```java
@FXML
private void submitOrder(ActionEvent event);
```

- Call `loader.setControllerFactory(...)` to supply a factory that constructs the controller with the service client before calling `loader.load()`. `setControllerFactory()` overrides `FXMLLoader`'s default no-arg reflective instantiation, enabling constructor dependency injection before @FXML injection and `initialize()` occur.