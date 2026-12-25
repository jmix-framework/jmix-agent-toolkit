---
name: jmix-create-dto-entity
description: Create or change Jmix DTO entities and other non-persistent transfer models for UI data containers, REST/API payloads, custom data stores, external data, or calculated read models.
---

# Create DTO Entity

Use this skill when a non-JPA model must take part in Jmix metadata, UI data containers, or DataManager-backed custom data stores.

## Steps

1. Decide whether the model needs Jmix metadata: it does when it is bound to Flow UI components, localized as an entity, or handled by a custom data store. An internal service or API payload not shown in Jmix UI is a plain Java class or record; don't add `@JmixEntity` just because a class is called DTO.
2. Add `@JmixEntity`; use `annotatedPropertiesOnly = true` when only selected fields should become entity attributes.
3. Add `@JmixId` on a stable unique attribute, or on a UUID id with `@JmixGeneratedValue`.
4. Add `@InstanceName` when the DTO appears in pickers, grids, or captions.
5. Add `@JmixProperty(mandatory = true)` for required attributes (a DTO has no `@Column`).
6. Create instances with `Metadata.create()` or `DataManager.create()`, not a constructor (see **Forbidden**).
7. Add message keys for the DTO entity and its attributes when they are user-facing.
8. If users with a resource role see the DTO in UI, grant the DTO entity and its attributes in that role (see **Forbidden**, and `jmix-create-resource-role`).
9. For a calculated grid or API response, return a DTO list from a service (**UI Usage**). Use `@Store(name = "...")` only when a real custom data store exists and the DTO must support generic CRUD through `DataManager`.
10. Verify (below).

## DTO Entity Template

```java
import io.jmix.core.entity.annotation.JmixGeneratedValue;
import io.jmix.core.entity.annotation.JmixId;
import io.jmix.core.metamodel.annotation.InstanceName;
import io.jmix.core.metamodel.annotation.JmixEntity;
import io.jmix.core.metamodel.annotation.JmixProperty;

import java.math.BigDecimal;
import java.util.UUID;

@JmixEntity(annotatedPropertiesOnly = true)
public class CustomerSummary {
    @JmixId
    @JmixGeneratedValue
    @JmixProperty(mandatory = true)
    private UUID id;

    @InstanceName
    @JmixProperty(mandatory = true)
    private String name;

    @JmixProperty
    private BigDecimal totalAmount;

    // getters and setters
}
```

## UI Usage

For a DTO collection shown in a view, use a collection container and load it from a service through a load delegate. Without a delegate, `DataManager` loads nothing for a DTO: the grid stays empty and only a WARN is logged.

```xml
<collection id="customerSummariesDc" class="com.company.app.entity.CustomerSummary">
    <loader id="customerSummariesDl" readOnly="true"/>
</collection>
```

```java
@Install(to = "customerSummariesDl", target = Target.DATA_LOADER)
private List<CustomerSummary> customerSummariesDlLoadDelegate(LoadContext<CustomerSummary> loadContext) {
    return summaryService.loadSummaries();
}
```

## Verify

1. Static inspection (Gate 1): run `jmix-ide-static-analysis` (get_file_problems) on the view XML that binds the DTO container. It flags a container `class` or property path that does not resolve, which the compiler never checks.
2. Confirm any annotation not in the template with `jmix-verify-api-symbol` before you type it.

## Forbidden

- `@Entity`, `@MappedSuperclass`, `@Table`, `@Column`, or a Liquibase changelog for a DTO entity. An abstract DTO ancestor gets `@JmixEntity` and nothing else: with `@MappedSuperclass` it lands in `persistence.xml` and its attributes get the JPA `undefined` store instead of `noop`; without `@JmixEntity` its fields are not attributes, and a column bound to one fails at view init.
- A constructor for a DTO with a `@JmixGeneratedValue` id: the id stays null and the view fails when the loader fills the container (`IllegalStateException: Generated ID is null`). Use `Metadata.create()` or `DataManager.create()`.
- A UI-bound attribute that is not a `@JmixProperty`, or a container `class` that points at the wrong type: compiles, fails at view init.
- A resource role that grants the view but not the DTO: the data grid silently drops every column the user may not view. Add `@EntityPolicy(entityClass = <Dto>.class, actions = EntityPolicyAction.READ)` and `@EntityAttributePolicy(entityClass = <Dto>.class, attributes = "*", action = EntityAttributePolicyAction.VIEW)`.
- Lombok `@Data` or generated `equals()` / `hashCode()` on Jmix entities.
- A custom data store invented for a calculated grid or API response.
