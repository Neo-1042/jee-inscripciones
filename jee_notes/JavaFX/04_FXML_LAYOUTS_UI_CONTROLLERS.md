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

