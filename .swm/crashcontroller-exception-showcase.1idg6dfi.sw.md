---
title: CrashController Exception Showcase
---
# Introduction

This document explains the rationale and main points behind the implementation of a controller designed to demonstrate exception handling in the application.

We will cover:

1. Why a dedicated controller is used to trigger exceptions.
2. How the exception is triggered and what it illustrates.
3. The role of the error view in handling exceptions.

# purpose of the crash controller

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/system/CrashController.java" line="18">

---

The controller exists solely to showcase what happens when an exception is thrown during request handling. This is useful for testing and demonstrating the application's error handling mechanisms without affecting normal functionality. It is deliberately minimal and isolated from other business logic.

```java
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;

/**
 * Controller used to showcase what happens when an exception is thrown
 *
 * @author Michael Isvy
 * <p/>
 * Also see how a view that resolves to "error" has been added ("error.html").
 */
@Controller
class CrashController {
```

---

</SwmSnippet>

# triggering an exception explicitly

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/system/CrashController.java" line="31">

---

The controller exposes a single GET endpoint <SwmToken path="src/main/java/org/springframework/samples/petclinic/system/CrashController.java" pos="31:5:6" line-data="	@GetMapping(&quot;/oups&quot;)">`/oups`</SwmToken> that immediately throws a runtime exception with a clear message. This direct approach ensures that when the endpoint is accessed, the exception flow is triggered predictably. It helps developers see how the framework and application respond to unexpected errors.

```java
	@GetMapping("/oups")
	public String triggerException() {
		throw new RuntimeException(
				"Expected: controller used to showcase what " + "happens when an exception is thrown");
	}

}
```

---

</SwmSnippet>

# error view integration

The class-level comment mentions that a view named "error" (typically <SwmPath>[src/…/templates/error.html](src/main/resources/templates/error.html)</SwmPath>) is configured to render when exceptions occur. This means the thrown exception will be caught by Spring’s error handling infrastructure, which then resolves to this error view. This setup demonstrates how the application gracefully handles exceptions by showing a user-friendly error page instead of a raw stack trace.

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUGV0Y2xpbmljX2phdmElM0ElM0FHaXJpLVN3aW1t" repo-name="Petclinic_java"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
