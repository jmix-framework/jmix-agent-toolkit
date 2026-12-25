# Single-table inheritance

Part of `jmix-configure-fetch-plan`. Read this when the entity uses single-table inheritance.

Given an abstract `Payment` with concrete subclasses `CardPayment` and `BankTransfer` in one table, `dataManager.load(Payment.class)` builds its `_base` plan from the requested metaclass only. Subclass attributes are never included, even though the returned row is the subclass, so this throws:

```java
Payment loaded = dataManager.load(Payment.class).id(id).one();
String authCode = ((CardPayment) loaded).getAuthCode();
// IllegalStateException: Cannot get unfetched attribute [authCode] ... [detached]
```

Load through the concrete subclass instead, whose plan has its own attributes; for a polymorphic list or a reference typed as the base class, re-load the instance you need through the subclass:

```java
CardPayment payment = dataManager.load(CardPayment.class)
        .id(baseTyped.getId())
        .fetchPlan(fp -> fp.addFetchPlan(FetchPlan.BASE).add("authCode"))
        .one();
```

Nothing catches this before runtime; a test must run the line that reads the attribute.
