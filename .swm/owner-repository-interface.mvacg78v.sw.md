---
title: Owner Repository Interface
---
# introduction

This document explains the design and implementation of the <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java" pos="38:4:4" line-data="public interface OwnerRepository extends Repository&lt;Owner, Integer&gt; {">`OwnerRepository`</SwmToken> interface in the Petclinic_java project. It answers these questions:

1. Why is <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java" pos="38:4:4" line-data="public interface OwnerRepository extends Repository&lt;Owner, Integer&gt; {">`OwnerRepository`</SwmToken> an interface extending Spring Data's Repository?
2. How are query methods defined and why use @Query annotations?
3. How does the interface handle pagination and fetching related entities?
4. What operations are exposed for Owner and related <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java" pos="41:11:11" line-data="	 * Retrieve all {@link PetType}s from the data store.">`PetType`</SwmToken> entities?

# why an interface extending Repository

<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java" pos="38:4:4" line-data="public interface OwnerRepository extends Repository&lt;Owner, Integer&gt; {">`OwnerRepository`</SwmToken> is an interface extending Spring Data's Repository interface for the Owner entity with Integer as the ID type. This design leverages Spring Data JPA's ability to generate implementations automatically based on method signatures and annotations. It avoids boilerplate code for common data access operations and keeps the data layer declarative.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java" line="27">

---

The interface groups all Owner-related data access methods in one place, making it easier to manage and extend. It also allows Spring to create proxies that handle transactions and query execution behind the scenes.

```java
/**
 * Repository class for <code>Owner</code> domain objects All method names are compliant
 * with Spring Data naming conventions so this interface can easily be extended for Spring
 * Data. See:
 * https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#repositories.query-methods.query-creation
 *
 * @author Ken Krebs
 * @author Juergen Hoeller
 * @author Sam Brannen
 * @author Michael Isvy
 */
public interface OwnerRepository extends Repository<Owner, Integer> {
```

---

</SwmSnippet>

# defining queries with @Query annotations

Instead of relying solely on method name conventions, this interface uses @Query annotations to define JPQL queries explicitly. This gives precise control over the queries, especially when fetching related entities or applying specific filters.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java" line="40">

---

For example, to fetch all <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java" pos="41:11:11" line-data="	 * Retrieve all {@link PetType}s from the data store.">`PetType`</SwmToken> entities ordered by name, a JPQL query is defined with @Query. This method is marked @Transactional(<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java" pos="45:4:4" line-data="	@Transactional(readOnly = true)">`readOnly`</SwmToken> = true) to optimize transaction handling for read operations.

```java
	/**
	 * Retrieve all {@link PetType}s from the data store.
	 * @return a Collection of {@link PetType}s.
	 */
	@Query("SELECT ptype FROM PetType ptype ORDER BY ptype.name")
	@Transactional(readOnly = true)
	List<PetType> findPetTypes();
```

---

</SwmSnippet>

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java" line="56">

---

Similarly, to find owners by last name prefix, a query uses a LIKE clause with a parameter. The DISTINCT keyword avoids duplicate owners when joining with pets. This method returns a Page of Owner objects to support pagination.

```java
	@Query("SELECT DISTINCT owner FROM Owner owner left join  owner.pets WHERE owner.lastName LIKE :lastName% ")
	@Transactional(readOnly = true)
	Page<Owner> findByLastName(@Param("lastName") String lastName, Pageable pageable);
```

---

</SwmSnippet>

# handling pagination and fetching related entities

Pagination is supported by methods returning Page<T> and accepting Pageable parameters. This allows clients to request subsets of data with sorting and size controls.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java" line="60">

---

Fetching related entities eagerly is done via JPQL join fetch clauses. For example, when finding an Owner by ID, the query fetches associated pets in the same query to avoid lazy loading issues later.

```java
	/**
	 * Retrieve an {@link Owner} from the data store by id.
	 * @param id the id to search for
	 * @return the {@link Owner} if found
	 */
	@Query("SELECT owner FROM Owner owner left join fetch owner.pets WHERE owner.id =:id")
	@Transactional(readOnly = true)
	Owner findById(@Param("id") Integer id);
```

---

</SwmSnippet>

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java" line="75">

---

The <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java" pos="80:6:6" line-data="	Page&lt;Owner&gt; findAll(Pageable pageable);">`findAll`</SwmToken> method also returns a paged list of all owners without filters.

```java
	/**
	 * Returnes all the owners from data store
	 **/
	@Query("SELECT owner FROM Owner owner")
	@Transactional(readOnly = true)
	Page<Owner> findAll(Pageable pageable);

}
```

---

</SwmSnippet>

# operations exposed for Owner and <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java" pos="41:11:11" line-data="	 * Retrieve all {@link PetType}s from the data store.">`PetType`</SwmToken>

The interface exposes:

- <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java" pos="46:6:8" line-data="	List&lt;PetType&gt; findPetTypes();">`findPetTypes()`</SwmToken>: returns all <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java" pos="41:11:11" line-data="	 * Retrieve all {@link PetType}s from the data store.">`PetType`</SwmToken> entities ordered by name.
- <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java" pos="58:6:6" line-data="	Page&lt;Owner&gt; findByLastName(@Param(&quot;lastName&quot;) String lastName, Pageable pageable);">`findByLastName`</SwmToken>(String, Pageable): finds owners whose last name starts with the given string, paged.
- <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java" pos="67:3:3" line-data="	Owner findById(@Param(&quot;id&quot;) Integer id);">`findById`</SwmToken>(Integer): fetches an owner by ID with pets eagerly loaded.
- save(Owner): saves or updates an Owner entity.
- <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java" pos="80:6:6" line-data="	Page&lt;Owner&gt; findAll(Pageable pageable);">`findAll`</SwmToken>(Pageable): returns all owners paged.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java" line="69">

---

The save method is declared without implementation, letting Spring Data provide it automatically.

```java
	/**
	 * Save an {@link Owner} to the data store, either inserting or updating it.
	 * @param owner the {@link Owner} to save
	 */
	void save(Owner owner);
```

---

</SwmSnippet>

This interface centralizes all Owner-related data access logic, using Spring Data JPA features to minimize boilerplate and optimize queries.

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUGV0Y2xpbmljX2phdmElM0ElM0FHaXJpLVN3aW1t" repo-name="Petclinic_java"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
