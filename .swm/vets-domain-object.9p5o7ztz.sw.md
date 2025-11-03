---
title: Vets Domain Object
---
# Introduction

This document explains the design and purpose of the Vets domain object in the Petclinic application. It answers these questions:

1. Why is there a dedicated Vets class instead of just using a list of Vet objects?
2. How does the Vets class support XML marshalling?
3. Why is the getter method implemented with lazy initialization?

# purpose of the Vets class

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/vet/Vets.java" line="18">

---

The Vets class is a simple domain object that wraps a list of Vet instances. It exists mainly to support the XML marshalling view used in the application. Instead of returning a raw list, the controller returns this wrapper object, which can be easily converted to XML by the framework. This design keeps the domain model clean and aligns with the view technology requirements.

```java
import java.util.ArrayList;
import java.util.List;

import jakarta.xml.bind.annotation.XmlElement;
import jakarta.xml.bind.annotation.XmlRootElement;

/**
 * Simple domain object representing a list of veterinarians. Mostly here to be used for
 * the 'vets' {@link org.springframework.web.servlet.view.xml.MarshallingView}.
 *
 * @author Arjen Poutsma
 */
@XmlRootElement
public class Vets {
```

---

</SwmSnippet>

# xml marshalling support

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/vet/Vets.java" line="18">

---

The class is annotated with @<SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/Vets.java" pos="22:10:10" line-data="import jakarta.xml.bind.annotation.XmlRootElement;">`XmlRootElement`</SwmToken>, marking it as the root element for XML serialization. The getter method for the list is annotated with @<SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/Vets.java" pos="21:10:10" line-data="import jakarta.xml.bind.annotation.XmlElement;">`XmlElement`</SwmToken>, indicating that the list elements should be included as XML elements. This setup enables the Spring MVC <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/Vets.java" pos="26:25:25" line-data=" * the &#39;vets&#39; {@link org.springframework.web.servlet.view.xml.MarshallingView}.">`MarshallingView`</SwmToken> to convert the Vets object into a well-formed XML document representing the collection of veterinarians.

```java
import java.util.ArrayList;
import java.util.List;

import jakarta.xml.bind.annotation.XmlElement;
import jakarta.xml.bind.annotation.XmlRootElement;

/**
 * Simple domain object representing a list of veterinarians. Mostly here to be used for
 * the 'vets' {@link org.springframework.web.servlet.view.xml.MarshallingView}.
 *
 * @author Arjen Poutsma
 */
@XmlRootElement
public class Vets {

	private List<Vet> vets;

	@XmlElement
	public List<Vet> getVetList() {
		if (vets == null) {
			vets = new ArrayList<>();
		}
		return vets;
	}

}
```

---

</SwmSnippet>

# lazy initialization of the vets list

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/vet/Vets.java" line="33">

---

The <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/Vets.java" pos="36:8:10" line-data="	public List&lt;Vet&gt; getVetList() {">`getVetList()`</SwmToken> method checks if the internal list is null and initializes it if needed. This lazy initialization avoids null pointer exceptions and ensures the list is always ready for use. It also means the list is only created when actually accessed, which can be a minor optimization.

```java
	private List<Vet> vets;

	@XmlElement
	public List<Vet> getVetList() {
		if (vets == null) {
			vets = new ArrayList<>();
		}
		return vets;
	}

}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUGV0Y2xpbmljX2phdmElM0ElM0FHaXJpLVN3aW1t" repo-name="Petclinic_java"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
