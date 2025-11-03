---
title: Visit Entity Class
---
# introduction

This document explains the design and purpose of the Visit entity class in the Petclinic application. It answers these questions:

1. Why is Visit modeled as an entity and what base class does it extend?
2. How are the visit date and description represented and validated?
3. Why does the constructor set the visit date to the current date?

# entity modeling and inheritance

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/Visit.java" line="28">

---

Visit is marked as a JPA entity and mapped to the "visits" table. It extends <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Visit.java" pos="36:8:8" line-data="public class Visit extends BaseEntity {">`BaseEntity`</SwmToken>, which typically provides an ID and common persistence-related fields. This setup allows Visit instances to be stored and retrieved from the database with minimal boilerplate.

```java
/**
 * Simple JavaBean domain object representing a visit.
 *
 * @author Ken Krebs
 * @author Dave Syer
 */
@Entity
@Table(name = "visits")
public class Visit extends BaseEntity {
```

---

</SwmSnippet>

# visit date representation and formatting

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/Visit.java" line="38">

---

The visit date is stored as a <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Visit.java" pos="40:3:3" line-data="	private LocalDate date;">`LocalDate`</SwmToken>, which captures just the date without time. It is annotated with @Column to map to the <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Visit.java" pos="38:9:9" line-data="	@Column(name = &quot;visit_date&quot;)">`visit_date`</SwmToken> column in the database. The @<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Visit.java" pos="39:2:2" line-data="	@DateTimeFormat(pattern = &quot;yyyy-MM-dd&quot;)">`DateTimeFormat`</SwmToken> annotation specifies the expected date pattern (<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Visit.java" pos="39:9:13" line-data="	@DateTimeFormat(pattern = &quot;yyyy-MM-dd&quot;)">`yyyy-MM-dd`</SwmToken>) for formatting and parsing, ensuring consistent input/output handling in the UI and data binding.

```java
	@Column(name = "visit_date")
	@DateTimeFormat(pattern = "yyyy-MM-dd")
	private LocalDate date;
```

---

</SwmSnippet>

# description field and validation

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/Visit.java" line="42">

---

The description field holds details about the visit. It is annotated with @<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Visit.java" pos="42:2:2" line-data="	@NotEmpty">`NotEmpty`</SwmToken> to enforce that every visit must have a non-empty description. This validation prevents saving incomplete visit records.

```java
	@NotEmpty
	private String description;

	/**
	 * Creates a new instance of Visit for the current date
	 */
	public Visit() {
		this.date = LocalDate.now();
	}
```

---

</SwmSnippet>

# constructor defaulting visit date

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/Visit.java" line="42">

---

The no-argument constructor initializes the visit date to the current date (<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Visit.java" pos="49:7:11" line-data="		this.date = LocalDate.now();">`LocalDate.now()`</SwmToken>). This design choice means that when a new Visit is created without specifying a date, it automatically assumes the visit is happening today. This reduces the chance of null or missing dates and aligns with typical usage where visits are recorded on the day they occur.

```java
	@NotEmpty
	private String description;

	/**
	 * Creates a new instance of Visit for the current date
	 */
	public Visit() {
		this.date = LocalDate.now();
	}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUGV0Y2xpbmljX2phdmElM0ElM0FHaXJpLVN3aW1t" repo-name="Petclinic_java"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
