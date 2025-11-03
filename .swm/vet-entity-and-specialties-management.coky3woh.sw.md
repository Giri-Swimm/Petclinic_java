---
title: Vet Entity and Specialties Management
---
# Introduction

This document explains the design and implementation choices behind the Vet entity and its management of specialties in the Petclinic_java project. We will cover:

1. How specialties are associated with a vet and why a Set is used.
2. How the internal specialties collection is managed and exposed.
3. How specialties are sorted and presented externally.
4. How specialties are added and counted.

# specialties association and data structure choice

The Vet entity uses a many-to-many relationship with Specialty entities, mapped via a join table <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/Vet.java" pos="49:9:9" line-data="	@JoinTable(name = &quot;vet_specialties&quot;, joinColumns = @JoinColumn(name = &quot;vet_id&quot;),">`vet_specialties`</SwmToken>. This reflects that a vet can have multiple specialties and each specialty can belong to multiple vets. The specialties are stored internally as a Set to avoid duplicates and to optimize membership operations.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/vet/Vet.java" line="48">

---

The fetch type is EAGER, meaning specialties are loaded immediately with the vet entity. This is useful because specialties are often needed whenever a vet is accessed, avoiding additional queries.

```java
	@ManyToMany(fetch = FetchType.EAGER)
	@JoinTable(name = "vet_specialties", joinColumns = @JoinColumn(name = "vet_id"),
			inverseJoinColumns = @JoinColumn(name = "specialty_id"))
	private Set<Specialty> specialties;
```

---

</SwmSnippet>

# internal management of specialties collection

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/vet/Vet.java" line="53">

---

The specialties collection is encapsulated with protected getter and setter methods named <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/Vet.java" pos="53:8:8" line-data="	protected Set&lt;Specialty&gt; getSpecialtiesInternal() {">`getSpecialtiesInternal`</SwmToken> and <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/Vet.java" pos="60:5:5" line-data="	protected void setSpecialtiesInternal(Set&lt;Specialty&gt; specialties) {">`setSpecialtiesInternal`</SwmToken>. This allows controlled access and lazy initialization of the Set if it is null. This pattern prevents null pointer issues and keeps the internal representation hidden from external classes.

```java
	protected Set<Specialty> getSpecialtiesInternal() {
		if (this.specialties == null) {
			this.specialties = new HashSet<>();
		}
		return this.specialties;
	}

	protected void setSpecialtiesInternal(Set<Specialty> specialties) {
		this.specialties = specialties;
	}
```

---

</SwmSnippet>

# exposing specialties sorted and immutable

The public <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/Vet.java" pos="65:8:8" line-data="	public List&lt;Specialty&gt; getSpecialties() {">`getSpecialties`</SwmToken> method returns a sorted, unmodifiable List of specialties. It copies the internal Set into a List, sorts it by the specialty name using <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/Vet.java" pos="67:1:1" line-data="		PropertyComparator.sort(sortedSpecs, new MutableSortDefinition(&quot;name&quot;, true, true));">`PropertyComparator`</SwmToken>, and then wraps it with <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/Vet.java" pos="68:3:5" line-data="		return Collections.unmodifiableList(sortedSpecs);">`Collections.unmodifiableList`</SwmToken>. This ensures that callers get a stable, read-only view of specialties in a predictable order, preventing accidental modifications.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/vet/Vet.java" line="64">

---

The use of @<SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/Vet.java" pos="64:2:2" line-data="	@XmlElement">`XmlElement`</SwmToken> on this method indicates it is exposed in XML serialization, so the sorted list is what external clients or APIs will see.

```java
	@XmlElement
	public List<Specialty> getSpecialties() {
		List<Specialty> sortedSpecs = new ArrayList<>(getSpecialtiesInternal());
		PropertyComparator.sort(sortedSpecs, new MutableSortDefinition("name", true, true));
		return Collections.unmodifiableList(sortedSpecs);
	}
```

---

</SwmSnippet>

# adding and counting specialties

The Vet class provides an <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/Vet.java" pos="75:5:5" line-data="	public void addSpecialty(Specialty specialty) {">`addSpecialty`</SwmToken> method that adds a specialty to the internal Set. This method encapsulates the modification logic and ensures the internal collection is properly initialized before adding.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/vet/Vet.java" line="71">

---

The <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/Vet.java" pos="71:5:5" line-data="	public int getNrOfSpecialties() {">`getNrOfSpecialties`</SwmToken> method returns the size of the internal Set, providing a quick way to know how many specialties a vet has without exposing the collection itself.

```java
	public int getNrOfSpecialties() {
		return getSpecialtiesInternal().size();
	}

	public void addSpecialty(Specialty specialty) {
		getSpecialtiesInternal().add(specialty);
	}

}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUGV0Y2xpbmljX2phdmElM0ElM0FHaXJpLVN3aW1t" repo-name="Petclinic_java"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
