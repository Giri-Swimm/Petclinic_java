---
title: 'PetController: Controller for Managing Pets in Petclinic'
---
# Introduction

This document explains the main design decisions behind the <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetController.java" pos="41:2:2" line-data="class PetController {">`PetController`</SwmToken> class in <SwmPath>[src/…/owner/PetController.java](src/main/java/org/springframework/samples/petclinic/owner/PetController.java)</SwmPath>. It covers:

1. How the controller handles loading necessary data for views.
2. How it validates and processes pet creation.
3. How it manages pet updates.

# loading model attributes for views

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/PetController.java" line="51">

---

The controller uses @<SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetController.java" pos="51:2:2" line-data="	@ModelAttribute(&quot;types&quot;)">`ModelAttribute`</SwmToken> methods to preload data needed by the views. For example, it loads all pet types so the UI can show a dropdown of pet types when creating or editing a pet. It also loads the owner based on the <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetController.java" pos="57:11:11" line-data="	public Owner findOwner(@PathVariable(&quot;ownerId&quot;) int ownerId) {">`ownerId`</SwmToken> path variable, and loads a pet if <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetController.java" pos="63:9:9" line-data="			@PathVariable(name = &quot;petId&quot;, required = false) Integer petId) {">`petId`</SwmToken> is provided. This keeps the handler methods clean and ensures the model always has the required data.

```java
	@ModelAttribute("types")
	public Collection<PetType> populatePetTypes() {
		return this.owners.findPetTypes();
	}

	@ModelAttribute("owner")
	public Owner findOwner(@PathVariable("ownerId") int ownerId) {
		return this.owners.findById(ownerId);
	}

	@ModelAttribute("pet")
	public Pet findPet(@PathVariable("ownerId") int ownerId,
			@PathVariable(name = "petId", required = false) Integer petId) {
		return petId == null ? new Pet() : this.owners.findById(ownerId).getPet(petId);
	}
```

---

</SwmSnippet>

# input validation setup

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/PetController.java" line="67">

---

The controller configures data binding and validation explicitly. It disallows binding the "id" field of the owner to prevent clients from tampering with it. For pets, it attaches a custom <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetController.java" pos="74:7:7" line-data="		dataBinder.setValidator(new PetValidator());">`PetValidator`</SwmToken> to enforce domain-specific validation rules beyond basic annotations.

```java
	@InitBinder("owner")
	public void initOwnerBinder(WebDataBinder dataBinder) {
		dataBinder.setDisallowedFields("id");
	}

	@InitBinder("pet")
	public void initPetBinder(WebDataBinder dataBinder) {
		dataBinder.setValidator(new PetValidator());
	}
```

---

</SwmSnippet>

# handling pet creation

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/PetController.java" line="77">

---

The GET handler for <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetController.java" pos="77:5:8" line-data="	@GetMapping(&quot;/pets/new&quot;)">`/pets/new`</SwmToken> initializes a new Pet instance, associates it with the owner, and puts it in the model for the form view. The POST handler validates the pet, including a check to reject duplicate pet names for the same owner. If validation fails, it redisplays the form with errors. On success, it saves the owner (which cascades to saving the pet) and redirects to the owner's page.

```java
	@GetMapping("/pets/new")
	public String initCreationForm(Owner owner, ModelMap model) {
		Pet pet = new Pet();
		owner.addPet(pet);
		model.put("pet", pet);
		return VIEWS_PETS_CREATE_OR_UPDATE_FORM;
	}

	@PostMapping("/pets/new")
	public String processCreationForm(Owner owner, @Valid Pet pet, BindingResult result, ModelMap model) {
		if (StringUtils.hasLength(pet.getName()) && pet.isNew() && owner.getPet(pet.getName(), true) != null) {
			result.rejectValue("name", "duplicate", "already exists");
		}

		owner.addPet(pet);
		if (result.hasErrors()) {
			model.put("pet", pet);
			return VIEWS_PETS_CREATE_OR_UPDATE_FORM;
		}

		this.owners.save(owner);
		return "redirect:/owners/{ownerId}";
	}
```

---

</SwmSnippet>

# handling pet updates

<SwmSnippet path="/src/main/java/org/springframework/samples/petclinic/owner/PetController.java" line="101">

---

The GET handler for <SwmToken path="src/main/java/org/springframework/samples/petclinic/owner/PetController.java" pos="101:5:12" line-data="	@GetMapping(&quot;/pets/{petId}/edit&quot;)">`/pets/{petId}/edit`</SwmToken> loads the existing pet and puts it in the model for the edit form. The POST handler validates the updated pet, and if valid, saves the owner with the updated pet and redirects back to the owner's page. Validation errors cause the form to be redisplayed.

```java
	@GetMapping("/pets/{petId}/edit")
	public String initUpdateForm(Owner owner, @PathVariable("petId") int petId, ModelMap model) {
		Pet pet = owner.getPet(petId);
		model.put("pet", pet);
		return VIEWS_PETS_CREATE_OR_UPDATE_FORM;
	}

	@PostMapping("/pets/{petId}/edit")
	public String processUpdateForm(@Valid Pet pet, BindingResult result, Owner owner, ModelMap model) {
		if (result.hasErrors()) {
			model.put("pet", pet);
			return VIEWS_PETS_CREATE_OR_UPDATE_FORM;
		}

		owner.addPet(pet);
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
