---
title: Pet Entity Class
---
# introduction

This document explains the design and key implementation choices of the Pet entity class in the Petclinic_java project. The Pet class models pets owned by users and tracks their details and visits.

We will cover:

1. How the Pet class represents its core attributes and relationships.
2. Why certain JPA annotations and collections are used.
3. How the class manages visits associated with a pet.

# entity definition and core attributes

The Pet class extends <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Pet.java" pos="45:8:8" line-data="public class Pet extends NamedEntity {">`NamedEntity`</SwmToken>, inheriting an ID and a name. It is annotated as a JPA entity mapped to the "pets" table, which allows it to be persisted in the database.

The <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Pet.java" pos="49:5:5" line-data="	private LocalDate birthDate;">`birthDate`</SwmToken> field stores the pet's birth date and is annotated with @Column and @<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Pet.java" pos="48:2:2" line-data="	@DateTimeFormat(pattern = &quot;yyyy-MM-dd&quot;)">`DateTimeFormat`</SwmToken> to map it to the <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Pet.java" pos="47:9:9" line-data="	@Column(name = &quot;birth_date&quot;)">`birth_date`</SwmToken> column and handle date formatting respectively. This ensures consistent storage and retrieval of date information.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/Pet.java" line="36">

---

The pet's type is represented by a many-to-one relationship with the <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Pet.java" pos="53:3:3" line-data="	private PetType type;">`PetType`</SwmToken> entity. This is mapped via @<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Pet.java" pos="51:2:2" line-data="	@ManyToOne">`ManyToOne`</SwmToken> and @<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Pet.java" pos="52:2:2" line-data="	@JoinColumn(name = &quot;type_id&quot;)">`JoinColumn`</SwmToken> on <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Pet.java" pos="52:9:9" line-data="	@JoinColumn(name = &quot;type_id&quot;)">`type_id`</SwmToken>. This design models the fact that many pets can share the same type (e.g., dog, cat) without duplicating type data.

```java
/**
 * Simple business object representing a pet.
 *
 * @author Ken Krebs
 * @author Juergen Hoeller
 * @author Sam Brannen
 */
@Entity
@Table(name = "pets")
public class Pet extends NamedEntity {

	@Column(name = "birth_date")
	@DateTimeFormat(pattern = "yyyy-MM-dd")
	private LocalDate birthDate;

	@ManyToOne
	@JoinColumn(name = "type_id")
	private PetType type;
```

---

</SwmSnippet>

# managing visits with eager loading and ordering

Visits are stored in a Set collection to avoid duplicates and maintain insertion order with <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Pet.java" pos="58:14:14" line-data="	private Set&lt;Visit&gt; visits = new LinkedHashSet&lt;&gt;();">`LinkedHashSet`</SwmToken>. The visits field is annotated with @<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Pet.java" pos="55:2:2" line-data="	@OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER)">`OneToMany`</SwmToken>, specifying cascade ALL so that changes to a pet propagate to its visits.

<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Pet.java" pos="55:17:19" line-data="	@OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER)">`FetchType.EAGER`</SwmToken> is used here to load visits immediately with the pet, which is useful when visit data is frequently needed alongside pet details.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/Pet.java" line="55">

---

@<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Pet.java" pos="56:2:2" line-data="	@JoinColumn(name = &quot;pet_id&quot;)">`JoinColumn`</SwmToken> on <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Pet.java" pos="56:9:9" line-data="	@JoinColumn(name = &quot;pet_id&quot;)">`pet_id`</SwmToken> links visits back to their pet, and @<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Pet.java" pos="57:2:2" line-data="	@OrderBy(&quot;visit_date ASC&quot;)">`OrderBy`</SwmToken>("<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Pet.java" pos="57:5:5" line-data="	@OrderBy(&quot;visit_date ASC&quot;)">`visit_date`</SwmToken> ASC") ensures visits are always sorted by date ascending. This ordering simplifies displaying visits chronologically.

```java
	@OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER)
	@JoinColumn(name = "pet_id")
	@OrderBy("visit_date ASC")
	private Set<Visit> visits = new LinkedHashSet<>();
```

---

</SwmSnippet>

# visit management methods

The <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Pet.java" pos="80:5:5" line-data="	public void addVisit(Visit visit) {">`addVisit`</SwmToken> method encapsulates adding a visit to the pet's visits collection. This keeps the collection management internal and consistent.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/Pet.java" line="76">

---

The <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Pet.java" pos="76:8:8" line-data="	public Collection&lt;Visit&gt; getVisits() {">`getVisits`</SwmToken> method exposes the visits collection as a read-only Collection interface, preventing external code from replacing the entire set but allowing iteration and inspection.

```java
	public Collection<Visit> getVisits() {
		return this.visits;
	}

	public void addVisit(Visit visit) {
		getVisits().add(visit);
	}

}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUGV0Y2xpbmljX2phdmElM0ElM0FHaXJpLVN3aW1t" repo-name="Petclinic_java"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
