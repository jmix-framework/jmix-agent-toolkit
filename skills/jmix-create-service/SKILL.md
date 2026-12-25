---
name: jmix-create-service
description: Create Jmix service-layer business logic with DataManager, transactions, and no UI coupling.
---

# Create Service Logic

## Steps

1. Create a Spring `@Service` in the `service` package, with constructor injection.
2. Load and save through `DataManager`, not `EntityManager`. Create entities with `dataManager.create(...)`, never a constructor.
3. Put business rules and their validation in the service. It returns domain values or saved entities, never UI components, dialogs, or notifications; view controllers only call it.
4. Add `@Transactional` when the operation changes multiple entities or must be atomic.
   - Make remote requests that fetch data before the transaction starts. Inside it, recheck the data the requests depend on. Start it with `TransactionTemplate` or in another bean: Spring ignores `@Transactional` on a method called from its own class.
   - Start notifications, integration events, remote writes, and async work after commit (see **Event timing** in `jmix-add-entity-event-listener`), or record them in an outbox inside the transaction. If you wrap existing code in a wider transaction, move the effects it starts after commit too: inside the transaction they fire even if it rolls back.
   - By default, only a `RuntimeException` or an `Error` rolls the transaction back; a Kotlin class that extends `Exception` does not. Add any other exception the method throws to `@Transactional(rollbackFor = ...)`.
5. If a scheduler, `@Async`, or a listener calls the method, the thread has no logged-in user, and the first `DataManager` call throws `IllegalStateException: Authentication is not set` — see `jmix-run-background-code`.
6. Verify any unfamiliar Jmix/Vaadin symbol before typing it (`jmix-verify-api-symbol`). After writing the service, run static checks (`jmix-ide-static-analysis`) and the tests (Gate 2, `jmix-verify-bootrun`).
7. Check the service against **Forbidden**.

## Service Template

```java
import io.jmix.core.DataManager;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.util.UUID;

@Service
public class AccountService {

    private final DataManager dataManager;

    public AccountService(DataManager dataManager) {
        this.dataManager = dataManager;
    }

    @Transactional
    public Account transfer(UUID fromId, UUID toId, BigDecimal amount) {
        Account from = dataManager.load(Account.class).id(fromId).one();
        Account to = dataManager.load(Account.class).id(toId).one();
        if (from.getBalance().compareTo(amount) < 0) {
            throw new IllegalStateException("Insufficient funds on account " + from.getNumber());
        }
        from.setBalance(from.getBalance().subtract(amount));
        to.setBalance(to.getBalance().add(amount));

        dataManager.saveWithoutReload(to);     // result not used
        return dataManager.save(from);         // caller gets the saved instance
    }
}
```

## DataManager

- `save(entity)` reloads the entity and returns the saved instance. When you don't use the result, call `saveWithoutReload(...)`; for a `SaveContext`, `saveContext.setDiscardSaved(true)`.
- Scalar or aggregate data: `dataManager.loadValues()`. Pessimistic lock: `lockMode()` on the load. Hard delete: `saveContext.setHint(PersistenceHints.SOFT_DELETION, false)`.

## Forbidden

- Using the argument of `save(...)` after the call: after an update it keeps the old version, so saving it again throws `OptimisticLockException`, and it lacks what listeners set on save. Use the returned instance.
- `dataManager.save(entity)` with the result discarded: a pointless reload. Use `saveWithoutReload(...)`.
- `saveWithoutReload(saveContext)`: it compiles, then throws `IllegalArgumentException: MetaClass not found for class io.jmix.core.SaveContext`. Call `saveContext.setDiscardSaved(true)` and `save(saveContext)`.
- `@Transactional` on a `JmixDataRepository` method, default methods included: silently ignored, each save commits on its own. Put it on the calling service method or use `TransactionTemplate`.
- A global `rollbackOn` on your own `@EnableTransactionManagement`: ignored, because Jmix already declares `@EnableTransactionManagement`. Use `rollbackFor` on the method.
- A `PropertyCondition` whose path names a missing or non-persistent property, or whose value is null, an empty string, or an empty collection under `skipNullOrEmpty()` or `jmix.core.skip-null-or-empty-conditions-by-default=true`: Jmix drops it without an error, and the load runs without that filter. For a filter that restricts access, build the path from persistent properties you have checked, and reject a null or empty value before the load.
- Treating a null id as "new": `@JmixGeneratedValue` ids are assigned when the entity is created. Use `io.jmix.core.EntityStates#isNew(entity)`.
