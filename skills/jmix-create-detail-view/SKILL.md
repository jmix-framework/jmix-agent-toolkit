---
name: jmix-create-detail-view
description: Create a Jmix Flow UI detail view with XML descriptor, save-close action, messages, and policies.
---

# Create Detail View

## Steps

1. Controller under `view/<entityname>/`, extending `StandardDetailView<Entity>`, annotated as
   in **Controller template**. In a Jmix add-on module (no `MainView`, must not reference the
   application) use `layout = DefaultMainViewParent.class`
   (`io.jmix.flowui.view.DefaultMainViewParent`).
2. XML descriptor as in **XML skeleton**. To-many attribute shown: first read
   `references/to-many-attribute.md`. Reference attribute: first read
   `references/reference-fields.md`. Records open in read mode: first read
   `references/read-mode.md`. Form with a `tabSheet`: read **When the form has a `tabSheet`**.
3. One form component per attribute, by **Field component mapping**. A `comboBox` whose items
   are set in the controller: read **When a `comboBox` gets its items in the controller**.
4. `InitEntityEvent` sets UI-only defaults; a required persistent default belongs on the
   entity (`jmix-create-entity`, **Required-field defaults**).
5. Cross-field or programmatic validation: read **When the save needs cross-field or manual
   validation**.
6. Message keys for the title and field labels (`jmix-add-i18n-keys`).
7. A view policy for `Entity.detail` in every role that opens the view, including views opened
   only as dialogs (`jmix-create-resource-role`).
8. Before finishing, check the descriptor against **Forbidden**.

Styling a field or a component built in the controller: read `jmix-style-ui` first.

## Controller template

```java
@Route(value = "customers/:id", layout = MainView.class)
@ViewController(id = "Customer.detail")
@ViewDescriptor(path = "customer-detail-view.xml")
@EditedEntityContainer("customerDc")
public class CustomerDetailView extends StandardDetailView<Customer> {
}
```

## XML skeleton

```xml
<view xmlns="http://jmix.io/schema/flowui/view"
      title="msg://customerDetailView.title"
      focusComponent="form">
    <data>
        <instance id="customerDc" class="com.company.app.entity.Customer">
            <fetchPlan extends="_base"/>
            <loader id="customerDl"/>
        </instance>
    </data>
    <facets>
        <dataLoadCoordinator auto="true"/>
    </facets>
    <actions>
        <action id="saveCloseAction" type="detail_saveClose"/>
        <action id="closeAction" type="detail_close"/>
    </actions>
    <layout>
        <formLayout id="form" dataContainer="customerDc">
            <textField id="nameField" property="name"/>
        </formLayout>
        <hbox id="detailActions">
            <button id="saveAndCloseButton" action="saveCloseAction"/>
            <button id="closeButton" action="closeAction"/>
        </hbox>
    </layout>
</view>
```

## Field component mapping

| Property type | Component |
| --- | --- |
| `String` short / long text | `textField` / `textArea` |
| `Integer` | `integerField` |
| `Long` | `integerField` or `numberField`, as the project does |
| `BigDecimal` | `bigDecimalField` |
| `Boolean` | `checkbox` |
| `LocalDate` / `LocalDateTime` | `datePicker` / `dateTimePicker` |
| Jmix enum | `select` or `comboBox` |
| Entity reference | `entityComboBox` or `entityPicker` |

If the project uses a different pattern for a type, follow it. Otherwise use the component in
the table rather than a `textField` for a numeric, date/time, boolean or reference property.

## Forbidden

`compileJava` does not check `*-view.xml`; the failures marked *render* throw only when the
view opens.

- `entityComboBox` on an enum attribute, or an `enumClass` attribute on it: *render*
  `IllegalStateException: Range is enumeration`. Bind a plain `comboBox`/`select` to the property.
- An `itemsQuery` without `byInstanceName="true"` whose JPQL is not in a nested `<query>`
  element (*render* `Nested 'query' element is missing`), or does not use `:searchString`
  (`Parameter 'searchString' is not used` at dropdown fetch). See `references/reference-fields.md`.
- A JPQL `itemsQuery` without `searchStringFormat` and `escapeValueForLike`: the dropdown opens
  empty and every gate stays green.
- A reference field with no item source (lookup action, `itemsContainer` or `itemsQuery`).
- Missing `detail_saveClose`, or a "read-only" descriptor with only `detail_close` and every
  field `readOnly="true"`: new entities cannot be saved. Read mode is set on the list side
  (`references/read-mode.md`).
- A checkbox bound to a `@NotNull Boolean` without `required="false"` when unchecked `false` is
  valid: the field counts unchecked as empty and the save silently does nothing.
- A text field with a live `valueChangeMode` (`EAGER`, `LAZY`, `TIMEOUT`) without
  `trimEnabled="false"`: trailing spaces and newlines are trimmed while the user types.
- `@ViewPolicy` on the view controller, or `@ViewPolicy("...")`: it is `@Target(METHOD)` on a
  `@ResourceRole` interface and takes `viewIds = …`; it has no `value()`.
- A `comboBox` bound in the descriptor while its items are set in `BeforeShowEvent`: opening a
  saved record fails.
- A `tab` with more than one child besides a `tooltip`: *render* `GuiDevelopmentException`
  ("should have a single child component"); a `lazy` tab fails when first selected. Wrap the
  sections in one `vbox`.
- `<markdown>` with neither a `content` attribute nor a nested `<content>` element: *render*
  exception. It is a Vaadin component; do not guess an `io.jmix.flowui…Markdown` import.
- An option dialog for a destructive action whose confirming action comes first or is
  `PRIMARY`: it gets focus, so Enter or Space confirms. Put cancel first or make it
  `withVariant(ActionVariant.PRIMARY)`.

## Special cases

### When a `comboBox` gets its items in the controller

Do not bind it in the descriptor if the items are set in `BeforeShowEvent`: the binding sets
the value before `setItems`. Call `setItems(…)` in `InitEvent`, or bind in code after it with
`setValueSource(new ContainerValueSource<>(container, "property"))`.

### When the save needs cross-field or manual validation

Put single-field rules on the component. A component created with
`uiComponents.create(ComboBox.class)` is a `JmixComboBox` (`TimePicker` → `TypedTimePicker`);
declare it with the Jmix type to call `setRequired` / `setRequiredMessage`. Rules across fields
go in a `ValidationEvent` handler. To normalize input (for example, trim it) before the
component validators run, override `validateView()` and normalize before `super.validateView()`.

### When the form has a `tabSheet`

Content of an inactive tab is disabled, and field validation skips disabled components. Keep
`required` and validators as UI hints, but enforce an invariant on a secondary tab in a
`ValidationEvent` handler that reads `getEditedEntity()`. Test saving without visiting the tab.
