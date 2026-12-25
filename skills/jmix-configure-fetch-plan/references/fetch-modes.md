# Fetch modes and N+1 queries

Part of `jmix-configure-fetch-plan`. Read this when you set a fetch mode or fix N+1 queries.

The XML attribute on a fetch-plan property is `fetch`, not `fetchMode`: `AUTO` (default), `JOIN`, `BATCH` or `UNDEFINED`.

```xml
<fetchPlan extends="_base">
    <property name="customer" fetch="JOIN"/>  <!-- to-one -->
    <property name="lines" fetch="BATCH"/>     <!-- to-many collection -->
</fetchPlan>
```

**`BATCH` may do nothing for a nested collection — measure, do not assume.** A collection of the loaded entity itself (`lines` when loading orders) comes in one query with the default mode. A collection under a reference (`order.lines` when loading payments) is loaded with one query per parent, with `BATCH` or without it:

```
... WHERE ORDER_ID = ?        -- repeated once for every row of the page
```

When a measurement shows the per-parent queries, take the collection out of the fetch plan and load it for the whole page with one repository query:

```java
// one query for the page, not one per parent
List<OrderLine> lines = orderLineRepository.findByOrderIdIn(orderIds);
```

Only a count of executed SQL (the `eclipselink.logging.sql` logger at DEBUG) shows which shape you got: `compileJava`, the IDE inspection and a green `test` all pass either way. Guard it with a test that asserts the query count does not grow with page size.

Never set `FetchMode.JOIN` on a to-one nested inside a `BATCH` collection. It looks like a way to add that reference to the collection query, but EclipseLink can throw at query time (seen on a paged load of a nested collection):

```
NullPointerException: Cannot invoke "java.util.Collection.toArray()" because "c" is null
```
