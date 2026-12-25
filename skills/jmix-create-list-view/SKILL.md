---
name: jmix-create-list-view
description: Create a Jmix Flow UI list view with XML descriptor, data loading, menu, messages, and policies.
---

# Create List View

Use this skill when creating a top-level list/search view for an entity.

## Steps

1. Controller under `view/<entityname>/`, extending `StandardListView<Entity>`, annotated as
   in **Controller template**. In a Jmix add-on module (no `MainView`, must not reference the
   application) use `layout = DefaultMainViewParent.class`
   (`io.jmix.flowui.view.DefaultMainViewParent`). `@LookupComponent` is needed only when the
   view also serves as an entity picker.
2. XML descriptor as in **XML skeleton**, with a visible button for every grid action users
   trigger. Entity with a reference to its own class: first read `references/hierarchy.md`.
   Filter, pagination or other state that should survive a page reload: first read
   `references/url-query-parameters.md`. A `<settings>` facet, or a grid layout that should
   persist between visits: first read `references/settings-facet.md`.
3. Records open read-only ("opens read-only", "read instead of edit"): use `list_read` in
   place of `list_edit` and keep `list_create` and `list_remove` with their buttons. A list
   with only a read action and no create/remove is almost always wrong; drop create or remove
   only when the user explicitly forbids them.
4. A `menu.xml` item for list views that appear in navigation.
5. Message keys for the title, the menu item and custom button captions (`jmix-add-i18n-keys`).
6. A view policy and a menu policy for `Entity.list` in every role that opens the view
   (`jmix-create-resource-role`).
7. Before finishing, check the descriptor and controller against **Forbidden**.

## Controller template

```java
@Route(value = "customers", layout = MainView.class)
@ViewController(id = "Customer.list")
@ViewDescriptor(path = "customer-list-view.xml")
@LookupComponent("customersDataGrid")
@DialogMode(width = "64em")
public class CustomerListView extends StandardListView<Customer> {
}
```

## XML skeleton

```xml
<view xmlns="http://jmix.io/schema/flowui/view"
      title="msg://customerListView.title"
      focusComponent="customersDataGrid">
    <data>
        <collection id="customersDc" class="com.company.app.entity.Customer">
            <fetchPlan extends="_base"/>
            <loader id="customersDl" readOnly="true">
                <query><![CDATA[select e from Customer e]]></query>
            </loader>
        </collection>
    </data>
    <facets>
        <dataLoadCoordinator auto="true"/>
    </facets>
    <layout>
        <hbox id="buttonsPanel" classNames="buttons-panel">
            <button id="createButton" action="customersDataGrid.createAction"/>
            <button id="editButton" action="customersDataGrid.editAction"/>
            <button id="removeButton" action="customersDataGrid.removeAction"/>
        </hbox>
        <dataGrid id="customersDataGrid" dataContainer="customersDc">
            <actions>
                <action id="createAction" type="list_create"/>
                <action id="editAction" type="list_edit"/>
                <action id="removeAction" type="list_remove"/>
            </actions>
            <columns>
                <column property="name"/>
            </columns>
        </dataGrid>
    </layout>
</view>
```

## Forbidden

`compileJava` does not check `*-view.xml`; the failures marked *render* throw only when the
view opens.

- Dropping `list_create` / `list_remove` when records should open read-only: `list_read`
  replaces `list_edit`, not the whole CRUD bar (step 3). `list_read` is an action type, not a
  `readOnly` descriptor attribute.
- A custom button or custom action without `text="msg://..."`: its caption is blank, and a UI
  test that finds buttons by their text cannot click it.
- A custom button handler typed with anything but `ClickEvent<JmixButton>`: *render*
  `DevelopmentException`, or the view opens and the click throws `IllegalArgumentException:
  argument type mismatch` or silently does nothing (`jmix-add-dialog-detail-flow`).
- An overridden `beforeEnter` (or `afterNavigation`) that does not call `super` on every path,
  including an early `return`: the `dataLoadCoordinator` loads inside `super.beforeEnter`, so
  the grid stays empty with no error. Do the custom work first, then always call `super`.
- An `@Install(target = Target.DATA_LOADER)` load delegate that returns anything but
  `List<E>`: *render* `ClassCastException`. The `<query>` in the loader needs no delegate.
- `<column width="…em">` or `"…ch"`: header and body cells resolve them against different font
  sizes, so columns drift apart. Use `rem` or `px`, also for "N characters wide".
- A `urlQueryParameters` binding whose `component` id is not in the layout: *render*
  `Component with id '<x>' not found`.
- `@ViewPolicy` / `@MenuPolicy` on the view controller, or `@ViewPolicy("...")`: both are
  `@Target(METHOD)` on a `@ResourceRole` interface and take `viewIds = …` / `menuIds = …`.
- On a view with a `<settings>` facet: checking a column width, order or visibility change in
  the browser without clearing the saved user settings first (`references/settings-facet.md`).
