---
title: 'PetTypeFormatter: Spring Formatter for PetType'
---
# Introduction

This document explains the rationale behind the implementation of the <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java" pos="37:4:4" line-data="public class PetTypeFormatter implements Formatter&lt;PetType&gt; {">`PetTypeFormatter`</SwmToken> class. It covers:

1. Why a custom formatter is needed for <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java" pos="27:28:28" line-data=" * Instructs Spring MVC on how to parse and print elements of type &#39;PetType&#39;. Starting">`PetType`</SwmToken>.
2. How the formatter converts between <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java" pos="27:28:28" line-data=" * Instructs Spring MVC on how to parse and print elements of type &#39;PetType&#39;. Starting">`PetType`</SwmToken> objects and their string representations.
3. How the formatter integrates with the repository to resolve <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java" pos="27:28:28" line-data=" * Instructs Spring MVC on how to parse and print elements of type &#39;PetType&#39;. Starting">`PetType`</SwmToken> instances.

# why use a custom formatter for <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java" pos="27:28:28" line-data=" * Instructs Spring MVC on how to parse and print elements of type &#39;PetType&#39;. Starting">`PetType`</SwmToken>

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java" line="26">

---

Spring MVC requires a way to convert between string values from web forms and domain objects. <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java" pos="37:4:4" line-data="public class PetTypeFormatter implements Formatter&lt;PetType&gt; {">`PetTypeFormatter`</SwmToken> implements Spring's Formatter interface to handle this conversion specifically for <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java" pos="27:28:28" line-data=" * Instructs Spring MVC on how to parse and print elements of type &#39;PetType&#39;. Starting">`PetType`</SwmToken> objects. This replaces older <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java" pos="29:3:3" line-data=" * PropertyEditors. See the following links for more details: - The Spring ref doc:">`PropertyEditors`</SwmToken> with a cleaner, more flexible approach introduced in Spring <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java" pos="28:7:9" line-data=" * from Spring 3.0, Formatters have come as an improvement in comparison to legacy">`3.0`</SwmToken>. The formatter is annotated with @Component so Spring can detect and register it automatically for use in data binding.

```java
/**
 * Instructs Spring MVC on how to parse and print elements of type 'PetType'. Starting
 * from Spring 3.0, Formatters have come as an improvement in comparison to legacy
 * PropertyEditors. See the following links for more details: - The Spring ref doc:
 * https://docs.spring.io/spring-framework/docs/current/spring-framework-reference/core.html#format
 *
 * @author Mark Fisher
 * @author Juergen Hoeller
 * @author Michael Isvy
 */
@Component
public class PetTypeFormatter implements Formatter<PetType> {
```

---

</SwmSnippet>

# how the formatter converts <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java" pos="27:28:28" line-data=" * Instructs Spring MVC on how to parse and print elements of type &#39;PetType&#39;. Starting">`PetType`</SwmToken> to string

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java" line="46">

---

The print method defines how a <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java" pos="47:7:7" line-data="	public String print(PetType petType, Locale locale) {">`PetType`</SwmToken> object is converted to a string for display in the UI. It simply returns the name of the <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java" pos="47:7:7" line-data="	public String print(PetType petType, Locale locale) {">`PetType`</SwmToken>, which is the meaningful identifier users recognize.

```java
	@Override
	public String print(PetType petType, Locale locale) {
		return petType.getName();
	}
```

---

</SwmSnippet>

# how the formatter converts string to <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java" pos="27:28:28" line-data=" * Instructs Spring MVC on how to parse and print elements of type &#39;PetType&#39;. Starting">`PetType`</SwmToken>

The parse method converts a string back into a <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java" pos="27:28:28" line-data=" * Instructs Spring MVC on how to parse and print elements of type &#39;PetType&#39;. Starting">`PetType`</SwmToken> object. It queries the <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java" pos="39:5:5" line-data="	private final OwnerRepository owners;">`OwnerRepository`</SwmToken> for all available PetTypes, then searches for one whose name matches the input string. If none matches, it throws a <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java" pos="52:19:19" line-data="	public PetType parse(String text, Locale locale) throws ParseException {">`ParseException`</SwmToken> to indicate invalid input. This ensures that only valid PetTypes from the repository are accepted.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java" line="39">

---

The repository is injected via constructor injection, which makes the formatter easier to test and keeps dependencies explicit.

```java
	private final OwnerRepository owners;

	@Autowired
	public PetTypeFormatter(OwnerRepository owners) {
		this.owners = owners;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java" line="51">

---

&nbsp;

```java
	@Override
	public PetType parse(String text, Locale locale) throws ParseException {
		Collection<PetType> findPetTypes = this.owners.findPetTypes();
		for (PetType type : findPetTypes) {
			if (type.getName().equals(text)) {
				return type;
			}
		}
		throw new ParseException("type not found: " + text, 0);
	}

}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUGV0Y2xpbmljX2phdmElM0ElM0FHaXJpLVN3aW1t" repo-name="Petclinic_java"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
