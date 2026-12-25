# To-many attribute in a detail view

Part of `jmix-create-detail-view`. Read this when the view shows a to-many attribute.

Nest a property-bound collection inside the edited `<instance>` and bind a `dataGrid` to it:

```xml
<instance id="orderDc" class="com.company.app.entity.Order">
    <fetchPlan extends="_base">
        <property name="products" fetchPlan="_instance_name"/>
    </fetchPlan>
    <loader id="orderDl"/>
    <collection id="productsDc" property="products"/>
</instance>
```

- The nested collection takes `property` only: no loader or query. It needs no `class`
  either; the property gives the type.
- Include the property in the parent fetch plan (`jmix-configure-fetch-plan`). Without it
  the grid still fills, but the rows and their references load lazily, a query at a time.
