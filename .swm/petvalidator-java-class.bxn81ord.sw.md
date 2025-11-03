---
title: PetValidator Java Class
---
# Introduction

This document explains the key design decisions behind the <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java" pos="32:4:4" line-data="public class PetValidator implements Validator {">`PetValidator`</SwmToken> class in <SwmPath>[src/…/owner/PetValidator.java](src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java)</SwmPath>. We will cover:

1. Why validation is implemented in a dedicated class instead of using annotations.
2. How the validator checks required fields for a Pet object.
3. How the validator restricts its scope to Pet instances only.

# why use a dedicated validator class

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java" line="18">

---

The <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java" pos="32:4:4" line-data="public class PetValidator implements Validator {">`PetValidator`</SwmToken> class implements Spring's Validator interface rather than using Bean Validation annotations. This choice is explicitly mentioned in the class comment: defining validation rules in Java code is easier for this case. This approach gives more control and flexibility over validation logic compared to declarative annotations, which can be limited or cumbersome for certain rules.

```java
import org.springframework.util.StringUtils;
import org.springframework.validation.Errors;
import org.springframework.validation.Validator;

/**
 * <code>Validator</code> for <code>Pet</code> forms.
 * <p>
 * We're not using Bean Validation annotations here because it is easier to define such
 * validation rule in Java.
 * </p>
 *
 * @author Ken Krebs
 * @author Juergen Hoeller
 */
public class PetValidator implements Validator {
```

---

</SwmSnippet>

# how required fields are validated

The validate method enforces that the Pet object has non-empty name, a type if the pet is new, and a birth date. It uses Spring's <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java" pos="41:5:7" line-data="		if (!StringUtils.hasLength(name)) {">`StringUtils.hasLength`</SwmToken> to check the name string and simple null checks for type and <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java" pos="52:6:6" line-data="			errors.rejectValue(&quot;birthDate&quot;, REQUIRED, REQUIRED);">`birthDate`</SwmToken>. If any of these validations fail, it registers an error with the Errors object, using the "required" error code.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java" line="34">

---

This method ensures that the minimum necessary data is present before the Pet object is processed or persisted.

```java
	private static final String REQUIRED = "required";

	@Override
	public void validate(Object obj, Errors errors) {
		Pet pet = (Pet) obj;
		String name = pet.getName();
		// name validation
		if (!StringUtils.hasLength(name)) {
			errors.rejectValue("name", REQUIRED, REQUIRED);
		}

		// type validation
		if (pet.isNew() && pet.getType() == null) {
			errors.rejectValue("type", REQUIRED, REQUIRED);
		}

		// birth date validation
		if (pet.getBirthDate() == null) {
			errors.rejectValue("birthDate", REQUIRED, REQUIRED);
		}
	}
```

---

</SwmSnippet>

# restricting validation to Pet instances

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java" line="56">

---

The supports method returns true only if the class passed in is assignable from Pet. This ensures that the validator is only applied to Pet objects, preventing accidental misuse on other types.

```java
	/**
	 * This Validator validates *just* Pet instances
	 */
	@Override
	public boolean supports(Class<?> clazz) {
		return Pet.class.isAssignableFrom(clazz);
	}

}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUGV0Y2xpbmljX2phdmElM0ElM0FHaXJpLVN3aW1t" repo-name="Petclinic_java"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
