---
title: NamedEntity Base Class
---
# Introduction

This document explains the rationale behind introducing a <SwmToken path="src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java" pos="29:4:4" line-data="public class NamedEntity extends BaseEntity {">`NamedEntity`</SwmToken> base class in the domain model. We will cover:

1. Why <SwmToken path="src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java" pos="29:4:4" line-data="public class NamedEntity extends BaseEntity {">`NamedEntity`</SwmToken> extends <SwmToken path="src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java" pos="22:24:24" line-data=" * Simple JavaBean domain object adds a name property to &lt;code&gt;BaseEntity&lt;/code&gt;. Used as">`BaseEntity`</SwmToken> and uses @<SwmToken path="src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java" pos="19:6:6" line-data="import jakarta.persistence.MappedSuperclass;">`MappedSuperclass`</SwmToken>.
2. Why a name property is added here instead of in individual entities.
3. How the <SwmToken path="src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java" pos="43:5:5" line-data="	public String toString() {">`toString`</SwmToken> method is overridden to return the name.

# why <SwmToken path="src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java" pos="29:4:4" line-data="public class NamedEntity extends BaseEntity {">`NamedEntity`</SwmToken> extends <SwmToken path="src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java" pos="22:24:24" line-data=" * Simple JavaBean domain object adds a name property to &lt;code&gt;BaseEntity&lt;/code&gt;. Used as">`BaseEntity`</SwmToken> and uses @<SwmToken path="src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java" pos="19:6:6" line-data="import jakarta.persistence.MappedSuperclass;">`MappedSuperclass`</SwmToken>

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java" line="18">

---

<SwmToken path="src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java" pos="29:4:4" line-data="public class NamedEntity extends BaseEntity {">`NamedEntity`</SwmToken> inherits from <SwmToken path="src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java" pos="22:24:24" line-data=" * Simple JavaBean domain object adds a name property to &lt;code&gt;BaseEntity&lt;/code&gt;. Used as">`BaseEntity`</SwmToken> to reuse common entity features like the identifier. Marking it with @<SwmToken path="src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java" pos="19:6:6" line-data="import jakarta.persistence.MappedSuperclass;">`MappedSuperclass`</SwmToken> means it won't be a standalone table but its properties will be included in subclasses' tables. This avoids redundant columns and keeps the database schema clean while sharing the name property across entities that need it.

```java
import jakarta.persistence.Column;
import jakarta.persistence.MappedSuperclass;

/**
 * Simple JavaBean domain object adds a name property to <code>BaseEntity</code>. Used as
 * a base class for objects needing these properties.
 *
 * @author Ken Krebs
 * @author Juergen Hoeller
 */
@MappedSuperclass
public class NamedEntity extends BaseEntity {
```

---

</SwmSnippet>

# why add a name property in <SwmToken path="src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java" pos="29:4:4" line-data="public class NamedEntity extends BaseEntity {">`NamedEntity`</SwmToken>

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java" line="31">

---

The name property is a common attribute for many domain objects (like PetType, Specialty, etc.). Centralizing it in <SwmToken path="src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java" pos="29:4:4" line-data="public class NamedEntity extends BaseEntity {">`NamedEntity`</SwmToken> avoids duplication and enforces consistency. This also simplifies maintenance since changes to the name attribute affect all subclasses automatically.

```java
	@Column(name = "name")
	private String name;

	public String getName() {
		return this.name;
	}
```

---

</SwmSnippet>

# overriding <SwmToken path="src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java" pos="43:5:5" line-data="	public String toString() {">`toString`</SwmToken> to return name

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java" line="42">

---

The <SwmToken path="src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java" pos="43:5:5" line-data="	public String toString() {">`toString`</SwmToken> method is overridden to return the name. This makes logging, debugging, and UI display more meaningful by showing the entity's name instead of a generic object reference or ID.

```java
	@Override
	public String toString() {
		return this.getName();
	}

}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUGV0Y2xpbmljX2phdmElM0ElM0FHaXJpLVN3aW1t" repo-name="Petclinic_java"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
