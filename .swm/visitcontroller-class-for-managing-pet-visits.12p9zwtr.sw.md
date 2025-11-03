---
title: VisitController Class for Managing Pet Visits
---
# Introduction

This document explains the key design decisions behind the <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/VisitController.java" pos="39:2:2" line-data="class VisitController {">`VisitController`</SwmToken> class, which manages pet visits in the Petclinic application. We will cover:

1. How the controller ensures data consistency and avoids binding issues.
2. How the controller prepares the model with necessary data before handling requests.
3. How new visits are created and processed through the web interface.

# preventing binding of the id field

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/VisitController.java" line="47">

---

The method annotated with @<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/VisitController.java" pos="47:2:2" line-data="	@InitBinder">`InitBinder`</SwmToken> disables binding of the "id" field from web forms. This prevents clients from maliciously or accidentally changing the database identifier of entities during form submission. It ensures that the id remains controlled by the server and database, avoiding data integrity issues.

```java
	@InitBinder
	public void setAllowedFields(WebDataBinder dataBinder) {
		dataBinder.setDisallowedFields("id");
	}
```

---

</SwmSnippet>

# preparing the model with pet and visit data

The method annotated with @<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/VisitController.java" pos="59:2:2" line-data="	@ModelAttribute(&quot;visit&quot;)">`ModelAttribute`</SwmToken>("visit") runs before every request handler in this controller. It loads the Owner and Pet entities based on the path variables <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/VisitController.java" pos="60:11:11" line-data="	public Visit loadPetWithVisit(@PathVariable(&quot;ownerId&quot;) int ownerId, @PathVariable(&quot;petId&quot;) int petId,">`ownerId`</SwmToken> and <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/VisitController.java" pos="56:6:6" line-data="	 * @param petId">`petId`</SwmToken>. It then creates a new Visit instance, associates it with the Pet, and adds both the Pet and Owner objects to the model map.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/VisitController.java" line="52">

---

This approach guarantees that the form views and processing methods always have fresh, consistent data for the pet and owner, and that the Visit object is ready to be bound to the form inputs. It also avoids relying on session state by reconstructing the necessary objects on each request.

```java
	/**
	 * Called before each and every @RequestMapping annotated method. 2 goals: - Make sure
	 * we always have fresh data - Since we do not use the session scope, make sure that
	 * Pet object always has an id (Even though id is not part of the form fields)
	 * @param petId
	 * @return Pet
	 */
	@ModelAttribute("visit")
	public Visit loadPetWithVisit(@PathVariable("ownerId") int ownerId, @PathVariable("petId") int petId,
			Map<String, Object> model) {
		Owner owner = this.owners.findById(ownerId);

		Pet pet = owner.getPet(petId);
		model.put("pet", pet);
		model.put("owner", owner);

		Visit visit = new Visit();
		pet.addVisit(visit);
		return visit;
	}
```

---

</SwmSnippet>

# handling new visit form display and submission

The GET handler for <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/VisitController.java" pos="75:5:20" line-data="	@GetMapping(&quot;/owners/{ownerId}/pets/{petId}/visits/new&quot;)">`/owners/{ownerId}/pets/{petId}/visits/new`</SwmToken> simply returns the view name for the visit creation form. Because of the @<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/VisitController.java" pos="59:2:2" line-data="	@ModelAttribute(&quot;visit&quot;)">`ModelAttribute`</SwmToken> method, the model already contains the Visit, Pet, and Owner objects needed to populate the form.

The POST handler processes the submitted form. It receives the validated Visit object and the Owner model attribute. If validation errors exist, it redisplays the form. Otherwise, it adds the new Visit to the Owner's pet, saves the Owner (which cascades the visit save), and redirects to the owner's details page.

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/VisitController.java" line="73">

---

This flow cleanly separates form display and processing, leverages Spring MVC's validation and data binding, and keeps the controller stateless by reconstructing model data on each request.

```java
	// Spring MVC calls method loadPetWithVisit(...) before initNewVisitForm is
	// called
	@GetMapping("/owners/{ownerId}/pets/{petId}/visits/new")
	public String initNewVisitForm() {
		return "pets/createOrUpdateVisitForm";
	}

	// Spring MVC calls method loadPetWithVisit(...) before processNewVisitForm is
	// called
	@PostMapping("/owners/{ownerId}/pets/{petId}/visits/new")
	public String processNewVisitForm(@ModelAttribute Owner owner, @PathVariable int petId, @Valid Visit visit,
			BindingResult result) {
		if (result.hasErrors()) {
			return "pets/createOrUpdateVisitForm";
		}

		owner.addVisit(petId, visit);
		this.owners.save(owner);
		return "redirect:/owners/{ownerId}";
	}

}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUGV0Y2xpbmljX2phdmElM0ElM0FHaXJpLVN3aW1t" repo-name="Petclinic_java"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
