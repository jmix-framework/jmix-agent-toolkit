# State that survives a page reload

Part of `jmix-create-list-view`. Read this when the view has a filter, pagination, or other state that should survive a page reload.

Bind the filter and pagination state to the URL, as the seed-scaffolded `user-list-view.xml` does:

```xml
<facets>
    <urlQueryParameters>
        <genericFilter component="genericFilter"/>
        <pagination component="pagination"/>
    </urlQueryParameters>
</facets>
...
<genericFilter id="genericFilter" dataLoader="customersDl">...</genericFilter>
<simplePagination id="pagination" dataLoader="customersDl"/>
```

- Both halves are mandatory: each `<urlQueryParameters>` child binds to a layout component by
  id. Without the component the view fails at open with `Component with id '<x>' not found`,
  and every test that opens the view fails. When copying from another view, copy the binding
  and the component, or neither.
