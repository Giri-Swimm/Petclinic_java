---
title: Owner Entity Class
---
# introduction

This document explains the design and main features of the Owner entity class in <SwmPath>[src/…/owner/Owner.java](src/main/java/org/springframework/samples/petclinic/owner/Owner.java)</SwmPath>.\
We will cover:

1. Why Owner extends Person and how it maps to the database.
2. How Owner manages its pets collection and why eager fetching is used.
3. The purpose of utility methods for pet retrieval and addition.
4. How visits are added to pets through the Owner class.

# owner entity and database mapping

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/Owner.java" line="36">

---

Owner extends Person, inheriting basic person attributes like first and last name. It is annotated with @Entity and @Table(name = "owners") to map it to the "owners" table in the database. This setup leverages JPA for ORM, making Owner a persistent entity.\
The class adds specific fields: address, city, and telephone, all marked with @<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Owner.java" pos="34:8:8" line-data="import jakarta.validation.constraints.NotEmpty;">`NotEmpty`</SwmToken> to enforce validation, and telephone has a digit constraint to ensure numeric input.

```java
/**
 * Simple JavaBean domain object representing an owner.
 *
 * @author Ken Krebs
 * @author Juergen Hoeller
 * @author Sam Brannen
 * @author Michael Isvy
 * @author Oliver Drotbohm
 */
@Entity
@Table(name = "owners")
public class Owner extends Person {
```

---

</SwmSnippet>

# managing pets collection

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/Owner.java" line="62">

---

Owner holds a list of Pet objects representing the pets owned. This is a one-to-many relationship annotated with @<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Owner.java" pos="62:2:2" line-data="	@OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER)">`OneToMany`</SwmToken>. <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Owner.java" pos="62:8:10" line-data="	@OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER)">`CascadeType.ALL`</SwmToken> means changes to Owner propagate to pets (persist, delete, etc.). <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Owner.java" pos="62:17:19" line-data="	@OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER)">`FetchType.EAGER`</SwmToken> loads pets immediately with the owner, which is useful because pet data is often needed alongside owner data.\
@<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Owner.java" pos="63:2:2" line-data="	@JoinColumn(name = &quot;owner_id&quot;)">`JoinColumn`</SwmToken>(name = <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Owner.java" pos="63:9:9" line-data="	@JoinColumn(name = &quot;owner_id&quot;)">`owner_id`</SwmToken>) links pets to their owner in the database. @<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Owner.java" pos="64:2:2" line-data="	@OrderBy(&quot;name&quot;)">`OrderBy`</SwmToken>("name") sorts pets by name when retrieved.\
This design keeps pet management encapsulated within Owner and ensures pets are always available when working with an Owner instance.

```java
	@OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER)
	@JoinColumn(name = "owner_id")
	@OrderBy("name")
	private List<Pet> pets = new ArrayList<>();
```

---

</SwmSnippet>

# pet retrieval and addition methods

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/Owner.java" line="95">

---

Owner provides methods to get pets by name or id, supporting case-insensitive name matching and optionally ignoring new (unsaved) pets. This helps avoid duplicates and supports UI or business logic that needs to check pet existence.\
The <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Owner.java" pos="95:5:5" line-data="	public void addPet(Pet pet) {">`addPet`</SwmToken> method only adds pets that are new, preventing duplicates or re-adding existing pets. This keeps the pets list consistent and avoids accidental overwrites.\
These methods encapsulate pet-related logic inside Owner, simplifying external code that interacts with pets.

```java
	public void addPet(Pet pet) {
		if (pet.isNew()) {
			getPets().add(pet);
		}
	}

	/**
	 * Return the Pet with the given name, or null if none found for this Owner.
	 * @param name to test
	 * @return a pet if pet name is already in use
	 */
	public Pet getPet(String name) {
		return getPet(name, false);
	}

	/**
	 * Return the Pet with the given id, or null if none found for this Owner.
	 * @param name to test
	 * @return a pet if pet id is already in use
	 */
	public Pet getPet(Integer id) {
		for (Pet pet : getPets()) {
			if (!pet.isNew()) {
				Integer compId = pet.getId();
				if (compId.equals(id)) {
					return pet;
				}
			}
		}
		return null;
	}

	/**
	 * Return the Pet with the given name, or null if none found for this Owner.
	 * @param name to test
	 * @return a pet if pet name is already in use
	 */
	public Pet getPet(String name, boolean ignoreNew) {
		name = name.toLowerCase();
		for (Pet pet : getPets()) {
			if (!ignoreNew || !pet.isNew()) {
				String compName = pet.getName();
				compName = compName == null ? "" : compName.toLowerCase();
				if (compName.equals(name)) {
					return pet;
				}
			}
		}
		return null;
	}
```

---

</SwmSnippet>

# adding visits to pets

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/Owner.java" line="154">

---

Owner has a method <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Owner.java" pos="159:5:5" line-data="	public Owner addVisit(Integer petId, Visit visit) {">`addVisit`</SwmToken> that adds a Visit to a specific Pet by <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/Owner.java" pos="156:6:6" line-data="	 * @param petId the identifier of the {@link Pet}, must not be {@literal null}.">`petId`</SwmToken>. It validates inputs and ensures the pet exists before delegating the visit addition to the Pet instance.\
This method centralizes visit management through Owner, reflecting the domain model where visits belong to pets, which belong to owners. It also supports method chaining by returning the Owner instance.

```java
	/**
	 * Adds the given {@link Visit} to the {@link Pet} with the given identifier.
	 * @param petId the identifier of the {@link Pet}, must not be {@literal null}.
	 * @param visit the visit to add, must not be {@literal null}.
	 */
	public Owner addVisit(Integer petId, Visit visit) {

		Assert.notNull(petId, "Pet identifier must not be null!");
		Assert.notNull(visit, "Visit must not be null!");

		Pet pet = getPet(petId);

		Assert.notNull(pet, "Invalid Pet identifier!");

		pet.addVisit(visit);

		return this;
	}

}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUGV0Y2xpbmljX2phdmElM0ElM0FHaXJpLVN3aW1t" repo-name="Petclinic_java"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
