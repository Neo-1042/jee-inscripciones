# FXML Layouts and UI Controllers

Separating declarative user interface markup from application logic in JavaFX clients. In a Java EE architecture, keeping layout definitions isolated from controller classes prevents UI code from tangling with remote service calls (such as JAX-RS or EJB clients), making screens easier to maintain, style with CSS, and test independently.

# Core Concepts

## Declarative FXML Markup Structure

**FXML** is an XML-based markup language that **describes a JavaFX scene graph** without writing imperative Java instantiation code. Each XML element maps directly to a JavaFX class and XML attributes map to bean properties on that class.

- **XML Namespaces**: Every FXML document declares the default JavaFX package namespace (`xmlns="[http://javafx.com/javafx/21](http://javafx.com/javafx/21)"`) alon