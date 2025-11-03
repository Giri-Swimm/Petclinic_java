---
title: OwnerController Class - Handles Owner-related Web Requests
---
# introduction

This document explains the main design decisions behind the <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java" pos="45:2:2" line-data="class OwnerController {">`OwnerController`</SwmToken> class, which manages web requests related to pet owners. We will cover:

1. How owner creation and update forms are initialized and processed.
2. How owner search and pagination are handled.
3. How owner details are displayed.

# handling owner creation and update forms

<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java" pos="45:2:2" line-data="class OwnerController {">`OwnerController`</SwmToken> uses a single view template for both creating and updating owners, referenced by a constant to avoid duplication and ease maintenance.

The controller initializes the creation form by adding a new Owner object to the model, so the form fields can bind to it. It processes the submitted form by validating the Owner object. If validation fails, it redisplays the form with errors; otherwise, it saves the owner and redirects to the owner's detail page. Similarly, for updates, it loads the existing owner by ID, populates the form, and upon submission, validates and saves the changes, redirecting back to the detail page.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java" line="65">

---

This approach keeps form handling consistent and leverages Spring's validation and data binding features.

```java
	@GetMapping("/owners/new")
	public String initCreationForm(Map<String, Object> model) {
		Owner owner = new Owner();
		model.put("owner", owner);
		return VIEWS_OWNER_CREATE_OR_UPDATE_FORM;
	}

	@PostMapping("/owners/new")
	public String processCreationForm(@Valid Owner owner, BindingResult result) {
		if (result.hasErrors()) {
			return VIEWS_OWNER_CREATE_OR_UPDATE_FORM;
		}

		this.owners.save(owner);
		return "redirect:/owners/" + owner.getId();
	}
```

---

</SwmSnippet>

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java" line="130">

---

&nbsp;

```java
	@GetMapping("/owners/{ownerId}/edit")
	public String initUpdateOwnerForm(@PathVariable("ownerId") int ownerId, Model model) {
		Owner owner = this.owners.findById(ownerId);
		model.addAttribute(owner);
		return VIEWS_OWNER_CREATE_OR_UPDATE_FORM;
	}

	@PostMapping("/owners/{ownerId}/edit")
	public String processUpdateOwnerForm(@Valid Owner owner, BindingResult result,
			@PathVariable("ownerId") int ownerId) {
		if (result.hasErrors()) {
			return VIEWS_OWNER_CREATE_OR_UPDATE_FORM;
		}

		owner.setId(ownerId);
		this.owners.save(owner);
		return "redirect:/owners/{ownerId}";
	}
```

---

</SwmSnippet>

# searching owners with pagination

The controller supports searching owners by last name with pagination to handle large result sets efficiently.

If no last name is provided, it defaults to an empty string to return all owners. It queries the repository with pagination parameters, returning a Page object. If no owners are found, it adds an error to the binding result and redisplays the search form. If exactly one owner is found, it redirects directly to that owner's detail page. If multiple owners are found, it adds pagination details and the list of owners to the model for display.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java" line="82">

---

This design improves user experience by handling different search outcomes appropriately and avoids overwhelming the UI with too many results at once.

```java
	@GetMapping("/owners/find")
	public String initFindForm(Map<String, Object> model) {
		model.put("owner", new Owner());
		return "owners/findOwners";
	}

	@GetMapping("/owners")
	public String processFindForm(@RequestParam(defaultValue = "1") int page, Owner owner, BindingResult result,
			Model model) {
		// allow parameterless GET request for /owners to return all records
		if (owner.getLastName() == null) {
			owner.setLastName(""); // empty string signifies broadest possible search
		}

		// find owners by last name
		Page<Owner> ownersResults = findPaginatedForOwnersLastName(page, owner.getLastName());
		if (ownersResults.isEmpty()) {
			// no owners found
			result.rejectValue("lastName", "notFound", "not found");
			return "owners/findOwners";
		}

		if (ownersResults.getTotalElements() == 1) {
			// 1 owner found
			owner = ownersResults.iterator().next();
			return "redirect:/owners/" + owner.getId();
		}

		// multiple owners found
		return addPaginationModel(page, model, ownersResults);
	}

	private String addPaginationModel(int page, Model model, Page<Owner> paginated) {
		model.addAttribute("listOwners", paginated);
		List<Owner> listOwners = paginated.getContent();
		model.addAttribute("currentPage", page);
		model.addAttribute("totalPages", paginated.getTotalPages());
		model.addAttribute("totalItems", paginated.getTotalElements());
		model.addAttribute("listOwners", listOwners);
		return "owners/ownersList";
	}

	private Page<Owner> findPaginatedForOwnersLastName(int page, String lastname) {
		int pageSize = 5;
		Pageable pageable = PageRequest.of(page - 1, pageSize);
		return owners.findByLastName(lastname, pageable);
	}
```

---

</SwmSnippet>

# displaying owner details

The controller provides a dedicated handler to display an owner's details by their ID.

It fetches the owner from the repository and returns a <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java" pos="155:3:3" line-data="	public ModelAndView showOwner(@PathVariable(&quot;ownerId&quot;) int ownerId) {">`ModelAndView`</SwmToken> pointing to the owner details view, with the owner object added to the model.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java" line="149">

---

This clear separation of the detail view handler simplifies routing and view rendering.

```java
	/**
	 * Custom handler for displaying an owner.
	 * @param ownerId the ID of the owner to display
	 * @return a ModelMap with the model attributes for the view
	 */
	@GetMapping("/owners/{ownerId}")
	public ModelAndView showOwner(@PathVariable("ownerId") int ownerId) {
		ModelAndView mav = new ModelAndView("owners/ownerDetails");
		Owner owner = this.owners.findById(ownerId);
		mav.addObject(owner);
		return mav;
	}

}
```

---

</SwmSnippet>

# data binding and model attributes

The controller restricts binding of the "id" field to prevent clients from manipulating it during form submissions, enhancing security.

It also defines a method annotated with @<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java" pos="60:2:2" line-data="	@ModelAttribute(&quot;owner&quot;)">`ModelAttribute`</SwmToken> to fetch an Owner by ID if present in the path variable, or create a new Owner otherwise. This method ensures that controller methods receive a properly initialized Owner object.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java" line="55">

---

These mechanisms streamline data handling and reduce boilerplate in request handlers.

```java
	@InitBinder
	public void setAllowedFields(WebDataBinder dataBinder) {
		dataBinder.setDisallowedFields("id");
	}

	@ModelAttribute("owner")
	public Owner findOwner(@PathVariable(name = "ownerId", required = false) Integer ownerId) {
		return ownerId == null ? new Owner() : this.owners.findById(ownerId);
	}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUGV0Y2xpbmljX2phdmElM0ElM0FHaXJpLVN3aW1t" repo-name="Petclinic_java"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
