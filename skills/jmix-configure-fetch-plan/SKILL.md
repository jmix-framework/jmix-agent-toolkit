---
name: jmix-configure-fetch-plan
description: Configure or audit Jmix fetch plans in XML views, fragments, DataManager loads, repositories, and entity events when loading references, avoiding N+1 queries, fixing unfetched attribute errors, or tuning data loading.
---

# Configure Fetch Plan

Use this skill when a task changes what entity attributes or references are loaded.

## Steps

1. List every attribute that the view, service, listener, renderer, mapper or test reads after the load, nested references included. If code reads a subclass-only attribute of an entity loaded or referenced through its base class, first read `references/single-table-inheritance.md` in this skill's folder.
2. Start from `_base`. Use a partial plan (one that does not extend `_base`) only for wide entities in large lists, and then list every local attribute read later.
3. Check the effective inherited plan before adding anything, and add only what is missing. `_base` already holds the references that an `@InstanceName` method depends on (`@DependsOnProperties`), each with its own `_base`: don't repeat them or add a shared plan for them, but check that the nested attributes you read are in it. A reference held with `_instance_name` has only its instance-name attributes.
4. In XML, a declared property merges into the inherited plan and never removes attributes; to load less, extend a narrower plan. In a fluent plan, re-adding a reference that `addFetchPlan(...)` already brought replaces its nested plan: `.addFetchPlan(FetchPlan.BASE).add("product", FetchPlan.INSTANCE_NAME)` leaves `product` with its name only.
5. Views: add every reference and child collection that a column, form field, renderer or nested container reads. Service and listener code: give the `DataManager` load a fluent `fetchPlan(...)` before reading references (inside `EntitySavingEvent` a reference outside the plan throws instead of lazy-loading; see `jmix-add-entity-event-listener`). If the loader or the code calls a `JmixDataRepository` method, see **JmixDataRepository** below.
6. Avoid deep multi-collection graphs in one load; use a second focused load. If you set a fetch mode (`fetch="JOIN"`, `fetch="BATCH"`) or the task is about N+1 queries, first read `references/fetch-modes.md` in this skill's folder.
7. Verify (see **Verify**).

## XML Pattern

```xml
<collection id="ordersDc" class="com.company.app.entity.Order">
    <fetchPlan extends="_base">
        <property name="customer" fetchPlan="_instance_name"/>
        <property name="lines" fetchPlan="_base">
            <property name="product" fetchPlan="_instance_name"/>
        </property>
    </fetchPlan>
    <loader id="ordersDl" readOnly="true">
        <query><![CDATA[select e from Order e]]></query>
    </loader>
</collection>
```

A reference `<property>` with neither `fetchPlan` nor nested properties gets `_base`. With nested `<property>` elements and no `fetchPlan`, it loads only the nested ones: add `fetchPlan="_base"` (or `_instance_name`) when anything reads the reference's own attributes.

## DataManager Pattern

```java
List<OrderLine> lines = dataManager.load(OrderLine.class)
        .query("select e from OrderLine e")
        .fetchPlan(fp -> fp.addFetchPlan(FetchPlan.BASE)
                .add("order", FetchPlan.INSTANCE_NAME)
                .add("product", p -> p.addFetchPlan(FetchPlan.BASE)
                        .add("supplier", FetchPlan.BASE)))
        .list();
```

A reference needs the two-argument `.add("order", FetchPlan.BASE)` (`FetchPlan.INSTANCE_NAME` when only its name is shown) or a nested builder as above. The one-argument `.add("order")`, which the Jmix docs example uses, compiles and runs but gives `order` an empty nested plan; the first `getNumber()` throws `IllegalStateException: Cannot get unfetched attribute`. The one-argument form is right for scalar properties only.

## Shared Plans

Use inline XML or fluent plans for one place. Put a named plan in `fetch-plans.xml` only when several places reuse the same graph; a new `fetch-plans.xml` must be registered with the `jmix.core.fetch-plans-config` property.

## Verify — compile is blind to fetch plans

`compileJava` reads neither view XML nor fetch-plan property names: a wrong or missing attribute shows only when the load path runs.

1. Check every `<property name="...">` and `.add("...")` against the entity source, and other symbols with `jmix-verify-api-symbol`.
2. **Gate 1:** run `jmix-ide-static-analysis` (get_file_problems) on the view or fragment XML; it flags an invalid property path inside a `<fetchPlan>`.
3. **Gate 2:** run the smallest test or view that reads the attributes after the load; only this catches an attribute that is mapped but not fetched.

## Forbidden

- One-argument `.add("reference")`: empty nested plan, `Cannot get unfetched attribute` on the first read. Use `.add("reference", FetchPlan.BASE)`.
- A dotted `.add("a.b", ...)`, or an XML `<property name="a">` with nested properties and no `fetchPlan`, when code reads `a`'s own attributes: `a` is in the plan only to hold `b` and arrives without them. Use a nested builder, or `fetchPlan="_base"` on the element.
- Reading a local attribute that the plan leaves out (a partial plan, or a reference held with `_instance_name`): `Cannot get unfetched attribute`, with no lazy rescue. Widen the plan of that entity or reference.
- Loading references in a loop, or leaving a reference read on every row to lazy loading (a reference missing from the plan loads silently on first read): one query per row. Put the reference in the root load's plan.
- Casting a base-class load to read a subclass-only attribute: `Cannot get unfetched attribute`. See `references/single-table-inheritance.md`.
- `FetchMode.JOIN` on a to-one inside a `BATCH` collection: can throw at query time. See `references/fetch-modes.md`.
- Trusting `fetch="BATCH"` to remove N+1 on a nested collection: still one query per parent. Count the SQL; see `references/fetch-modes.md`.
- `compileJava` as proof that a fetch plan is complete.

## JmixDataRepository

Pass a `FetchPlan` as the last method argument, or annotate the method with `@FetchPlan("name")` (`io.jmix.core.repository.FetchPlan`). A plain `String` parameter is bound as a query parameter, not a plan name. Build the plan with the `FetchPlans` bean: `fetchPlans.builder(Order.class).addFetchPlan(FetchPlan.BASE).add("customer", FetchPlan.INSTANCE_NAME).build()`.
