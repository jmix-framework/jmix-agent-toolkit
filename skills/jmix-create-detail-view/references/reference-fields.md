# Reference attributes

Part of `jmix-create-detail-view`. Read this when the entity has a reference attribute.

Pick the item source by the candidate set:

- **`entityComboBox` with `itemsQuery`** — preferred: it queries on every type-ahead and
  fetches only matching candidates.
- **`entityComboBox` with `itemsContainer`** — small, fixed sets loaded once at view open (a
  `<collection>` with a loader, `itemsContainer="refsDc"`). A record created in the lookup
  dialog is missing from the dropdown until the loader reloads.
- **`entityPicker` with lookup** — thousands of candidates that users browse rather than type.

Lookup and clear actions work on both components: `<action id="entityLookup"
type="entity_lookup"/>`, `type="entity_clear"`. Keep them when you change the item source.

**By instance name (Jmix 3.1+).** No JPQL; matches the String instance-name attributes
containing the typed text, ignoring case:

```xml
<entityComboBox id="refField" property="ref">
    <itemsQuery class="com.company.app.entity.Ref" byInstanceName="true"/>
</entityComboBox>
```

**With JPQL** (Jmix 3.0, or filtering on other attributes). `:searchString` is the raw input
unless `searchStringFormat` wraps it: an empty string when the dropdown opens, so `like ''`
returns nothing. Always set the format and escaping:

```xml
<entityComboBox id="refField" property="ref">
    <itemsQuery class="com.company.app.entity.Ref"
                searchStringFormat="(?i)%${inputString}%"
                escapeValueForLike="true">
        <query>
            <![CDATA[
            select e from Ref e
            where e.name like :searchString escape '\'
            order by e.name
            ]]>
        </query>
    </itemsQuery>
</entityComboBox>
```

A UI test of the picker's items must also fetch with the empty filter; a partial filter does
not catch a missing `searchStringFormat`.
