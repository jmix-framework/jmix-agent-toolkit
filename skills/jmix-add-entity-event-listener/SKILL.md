---
name: jmix-add-entity-event-listener
description: Add Jmix entity lifecycle event listeners to perform additional actions with saved or loaded entities.
---

# Add Entity Event Listener

Use this skill when business logic must react to entity save, change, delete, or load events.

## Event timing

Pick the event by what the handler must do, and decide before or after commit by the direction of failure:

- Change the entity's own attributes before they are written (normalization, values computed from local attributes): `EntitySavingEvent` with `@EventListener`. It is published for created and updated instances only, never on `remove`. A required persistent default still belongs at the entity layer (see `jmix-create-entity`).
- Reject the save or remove, or change other persistent data in the same transaction: `EntityChangedEvent` with `@EventListener`. It runs before commit; an exception rolls everything back.
- Change anything the database transaction cannot roll back (mail, an external API, file storage), however required it is: `EntityChangedEvent` with `@TransactionalEventListener`, after commit. Example: an uploaded file deleted before commit is gone even when a later step rolls the transaction back and the row stays.
- Set non-persistent attributes from loaded local attributes: `EntityLoadingEvent`.

## Steps

1. Create a Spring `@Component` in the `listener` package, as in the template.
2. `EntityChangedEvent` carries the id, the change type and the changed attributes, not the entity: load it by `event.getEntityId()`. A custom fetch plan must list every local attribute the listener reads (see `jmix-configure-fetch-plan`).
3. If the listener handles `Type.DELETED`, first read `references/deleted-events.md` in this skill's folder. If children removed by an `ON DELETE CASCADE` foreign key need per-row cleanup, first read `references/database-cascade.md`.
4. If an `EntitySavingEvent` listener must read a reference of the entity, first read `references/saving-event-reference.md`. If a stored value is computed from composition children (an order total from its lines), first read `references/derived-from-children.md`.
5. Check the listener against **Forbidden**.

## Listener template

```java
import io.jmix.core.DataManager;
import io.jmix.core.event.EntityChangedEvent;
import io.jmix.core.event.EntitySavingEvent;
import org.springframework.context.event.EventListener;
import org.springframework.stereotype.Component;

@Component
public class LedgerEntryEventListener {

    private final DataManager dataManager;
    private final LedgerService ledgerService;

    public LedgerEntryEventListener(DataManager dataManager, LedgerService ledgerService) {
        this.dataManager = dataManager;
        this.ledgerService = ledgerService;
    }

    @EventListener
    public void onLedgerEntrySaving(EntitySavingEvent<LedgerEntry> event) {
        LedgerEntry entry = event.getEntity();               // local attributes only
        if (entry.getReference() != null) {
            entry.setReference(entry.getReference().trim().toUpperCase());
        }
    }

    @EventListener                                           // before commit
    public void onLedgerEntryChanged(EntityChangedEvent<LedgerEntry> event) {
        if (event.getType() != EntityChangedEvent.Type.CREATED) {
            throw new UnsupportedOperationException("Posted ledger entries cannot be changed or deleted");
        }
        LedgerEntry entry = dataManager.load(event.getEntityId()).one();
        ledgerService.applyEntry(entry);
    }
}
```

## Forbidden

- Loading a deleted entity by `event.getEntityId()`: the row is gone, the load fails and rolls the delete back. Read the old values from `event.getChanges()` (`references/deleted-events.md`).
- `@TransactionalEventListener` for validation, immutable-record enforcement or required defaults: its exception never reaches the caller, and the operation stays saved. Use a before-commit `@EventListener`.
- A before-commit handler for a side effect the transaction cannot undo (mail, external APIs, file storage): it happens even when the transaction rolls back. Run it after commit.
- `EntitySavingEvent` to react to `remove`: it is not published. Listen to `EntityChangedEvent` and check `Type.DELETED`.
- Reading a reference in `EntitySavingEvent` that the saved instance has not loaded: `IllegalStateException: Cannot get unfetched attribute`, because lazy loading is off during a save (`references/saving-event-reference.md`). In `EntitySavingEvent` and `EntityLoadingEvent` read and write only local attributes.
- Changing the parent from a child's `EntitySavingEvent`: the parent is not in the save set, so nothing is written (`references/derived-from-children.md`).
- Validating, in an `EntityChangedEvent` listener, a write that can also violate a database constraint: the event arrives after the SQL flush, so the constraint error is raised first and the listener never runs.
