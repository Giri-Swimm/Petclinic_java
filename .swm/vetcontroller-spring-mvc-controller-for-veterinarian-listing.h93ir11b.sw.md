---
title: 'VetController: Spring MVC Controller for Veterinarian Listing'
---
# Introduction

This document explains the main design decisions behind the <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/VetController.java" pos="40:3:3" line-data="	public VetController(VetRepository clinicService) {">`VetController`</SwmToken> class, which handles veterinarian listing in the Petclinic application. We will cover:

1. Why <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/VetController.java" pos="40:3:3" line-data="	public VetController(VetRepository clinicService) {">`VetController`</SwmToken> uses pagination for the vet list.
2. How pagination is implemented and integrated with the view.
3. Why the controller returns a wrapper object (Vets) instead of a raw list.
4. How the controller supports both HTML and JSON responses.

# pagination for vet listing

The controller uses pagination to limit the number of vets shown per page, improving performance and usability when the vet list grows large. The method handling the HTML view, mapped to <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/VetController.java" pos="44:5:8" line-data="	@GetMapping(&quot;/vets.html&quot;)">`/vets.html`</SwmToken>, accepts a page number parameter with a default of 1. It then fetches a paginated subset of vets from the repository.

Pagination is done by creating a Pageable object with a fixed page size (5 vets per page) and the requested page index (page - 1, since pages are zero-based internally). This pageable is passed to the repository's <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/VetController.java" pos="67:5:5" line-data="		return vetRepository.findAll(pageable);">`findAll`</SwmToken> method, which returns a Page<Vet> containing the vets for that page plus metadata like total pages and total elements.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/vet/VetController.java" line="64">

---

This logic is encapsulated in the private method that creates the Pageable and calls the repository, keeping the controller method clean and focused on request handling.

```java
	private Page<Vet> findPaginated(int page) {
		int pageSize = 5;
		Pageable pageable = PageRequest.of(page - 1, pageSize);
		return vetRepository.findAll(pageable);
	}
```

---

</SwmSnippet>

# integrating pagination data into the model

After fetching the paginated vets, the controller adds pagination metadata and the current page's vet list to the model. This data is used by the view template to render the vet list and navigation controls.

The method that adds these attributes to the model sets:

- <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/VetController.java" pos="57:6:6" line-data="		model.addAttribute(&quot;currentPage&quot;, page);">`currentPage`</SwmToken>: the current page number
- <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/VetController.java" pos="58:6:6" line-data="		model.addAttribute(&quot;totalPages&quot;, paginated.getTotalPages());">`totalPages`</SwmToken>: total number of pages available
- <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/VetController.java" pos="59:6:6" line-data="		model.addAttribute(&quot;totalItems&quot;, paginated.getTotalElements());">`totalItems`</SwmToken>: total number of vets in the repository
- <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/VetController.java" pos="56:6:6" line-data="		List&lt;Vet&gt; listVets = paginated.getContent();">`listVets`</SwmToken>: the list of vets for the current page

Returning the view name <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/VetController.java" pos="61:4:6" line-data="		return &quot;vets/vetList&quot;;">`vets/vetList`</SwmToken> directs Spring MVC to render the corresponding template.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/vet/VetController.java" line="55">

---

This separation of concerns keeps pagination details out of the main handler method and makes the model preparation reusable.

```java
	private String addPaginationModel(int page, Page<Vet> paginated, Model model) {
		List<Vet> listVets = paginated.getContent();
		model.addAttribute("currentPage", page);
		model.addAttribute("totalPages", paginated.getTotalPages());
		model.addAttribute("totalItems", paginated.getTotalElements());
		model.addAttribute("listVets", listVets);
		return "vets/vetList";
	}
```

---

</SwmSnippet>

# using a wrapper object for vet collections

Both the HTML and JSON endpoints return a Vets object, which wraps a list of Vet instances. This is done to simplify object-to-XML or object-to-JSON mapping frameworks, which often require a root element or object rather than a raw collection.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/vet/VetController.java" line="70">

---

For example, the JSON endpoint mapped to <SwmPath>[src/…/templates/vets/](src/main/resources/templates/vets/)</SwmPath> returns a Vets instance containing all vets from the repository. This approach avoids issues with serializing bare collections and provides a consistent response structure.

```java
	@GetMapping({ "/vets" })
	public @ResponseBody Vets showResourcesVetList() {
		// Here we are returning an object of type 'Vets' rather than a collection of Vet
		// objects so it is simpler for JSon/Object mapping
		Vets vets = new Vets();
		vets.getVetList().addAll(this.vetRepository.findAll());
		return vets;
	}

}
```

---

</SwmSnippet>

# constructor injection of the repository

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/vet/VetController.java" line="38">

---

The controller receives its <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/VetController.java" pos="38:5:5" line-data="	private final VetRepository vetRepository;">`VetRepository`</SwmToken> dependency via constructor injection. This makes the dependency explicit and supports easier testing and configuration.

```java
	private final VetRepository vetRepository;

	public VetController(VetRepository clinicService) {
		this.vetRepository = clinicService;
	}
```

---

</SwmSnippet>

# summary of request mappings

- <SwmToken path="src/main/java/org/springframework/samples/petclinic/vet/VetController.java" pos="44:5:8" line-data="	@GetMapping(&quot;/vets.html&quot;)">`/vets.html`</SwmToken> returns a paginated HTML view of vets.
- <SwmPath>[src/…/templates/vets/](src/main/resources/templates/vets/)</SwmPath> returns all vets as JSON wrapped in a Vets object.

This dual approach supports both browser-based UI and API clients.

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUGV0Y2xpbmljX2phdmElM0ElM0FHaXJpLVN3aW1t" repo-name="Petclinic_java"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
