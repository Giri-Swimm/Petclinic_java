---
title: 'WelcomeController: Spring MVC Controller for Welcome Page'
---
# Introduction

This document explains the design choices behind the <SwmToken path="src/main/java/org/springframework/samples/petclinic/system/WelcomeController.java" pos="23:2:2" line-data="class WelcomeController {">`WelcomeController`</SwmToken> in the Petclinic application. We will cover:

1. Why a dedicated controller class was created for the welcome page.
2. How the controller handles HTTP requests and maps them to views.
3. The reasoning behind the simplicity of the controller's implementation.

# purpose of the <SwmToken path="src/main/java/org/springframework/samples/petclinic/system/WelcomeController.java" pos="23:2:2" line-data="class WelcomeController {">`WelcomeController`</SwmToken> class

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/system/WelcomeController.java" line="17">

---

The <SwmToken path="src/main/java/org/springframework/samples/petclinic/system/WelcomeController.java" pos="23:2:2" line-data="class WelcomeController {">`WelcomeController`</SwmToken> is a Spring MVC controller responsible for serving the welcome page of the application. It is annotated with @Controller, which marks it as a component that handles web requests and returns views. This separation keeps the welcome page logic isolated from other parts of the system, making the codebase easier to maintain and extend.

```java
package org.springframework.samples.petclinic.system;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
class WelcomeController {
```

---

</SwmSnippet>

# handling the root URL with a GET request

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/system/WelcomeController.java" line="25">

---

The controller defines a single method mapped to the root URL ("/") using @<SwmToken path="src/main/java/org/springframework/samples/petclinic/system/WelcomeController.java" pos="25:2:2" line-data="	@GetMapping(&quot;/&quot;)">`GetMapping`</SwmToken>. This method returns the logical view name "welcome", which Spring MVC resolves to the corresponding template or JSP page. This approach leverages Spring's convention-over-configuration to keep the controller minimal and focused on routing.

```java
	@GetMapping("/")
	public String welcome() {
		return "welcome";
	}

}
```

---

</SwmSnippet>

# simplicity and clarity in implementation

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/system/WelcomeController.java" line="25">

---

The welcome() method does not take any parameters or perform any business logic. Its sole responsibility is to direct users to the welcome page. This keeps the controller lightweight and avoids unnecessary complexity. The design choice here is to keep the controller as a straightforward entry point to the application.

```java
	@GetMapping("/")
	public String welcome() {
		return "welcome";
	}

}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUGV0Y2xpbmljX2phdmElM0ElM0FHaXJpLVN3aW1t" repo-name="Petclinic_java"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
