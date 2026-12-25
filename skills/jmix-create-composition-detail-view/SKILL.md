---
name: jmix-create-composition-detail-view
description: Add parent-child composition UI to a Jmix detail view, when a parent entity owns child records edited in dialogs via a property-bound collection container (no query loader).
---

# Create Composition Detail Editing

Use this skill when a parent entity owns child entities edited inside the parent detail view through a property-bound `<collection property=...>` container (no query loader). For a button/action that opens a standalone detail dialog, or a master-row selection that filters an independently query-loaded child grid, use `jmix-add-dialog-detail-flow` instead.

## Steps

1. The entity model must be a composition: `@Composition` on the parent collection, a required back reference on the child (`jmix-create-entity/references/composition.md`).
2. Create the child's own detail view, id `<Child>.detail`, with `jmix-create-detail-view`. The child grid's create and edit actions open it as a dialog.
3. In the parent detail XML, nest a property-bound `<collection property=...>` in the edited `<instance>` and add the property to the parent fetch plan (`jmix-create-detail-view/references/to-many-attribute.md`).
4. Bind a child `dataGrid` to it with `list_create` and `list_edit`, both with `openMode=DIALOG`, and `list_remove`, and give each action a visible button (pattern below).
5. Add the child detail view to `@ViewPolicy` of every role that edits the parent (`jmix-create-resource-role`).
6. Add messages for the child view title (`jmix-add-i18n-keys`).
7. If the parent shows a value computed from the children (an order total), read **When the parent shows a value computed from the children** below.

## XML Pattern

```xml
<instance id="orderDc" class="com.company.app.entity.Order">
    <fetchPlan extends="_base">
        <property name="lines" fetchPlan="_base"/>
    </fetchPlan>
    <loader id="orderDl"/>
    <collection id="linesDc" property="lines"/>
</instance>

<hbox id="lineButtonsPanel" classNames="buttons-panel">
    <button id="createLineButton" action="linesDataGrid.createAction"/>
    <button id="editLineButton" action="linesDataGrid.editAction"/>
    <button id="removeLineButton" action="linesDataGrid.removeAction"/>
</hbox>

<dataGrid id="linesDataGrid" dataContainer="linesDc">
    <actions>
        <action id="createAction" type="list_create">
            <properties>
                <property name="openMode" value="DIALOG"/>
            </properties>
        </action>
        <action id="editAction" type="list_edit">
            <properties>
                <property name="openMode" value="DIALOG"/>
            </properties>
        </action>
        <action id="removeAction" type="list_remove"/>
    </actions>
</dataGrid>
```

## Forbidden

- No child detail view: clicking "+" throws `NoSuchViewException: View '<Child>.detail' is not defined`. Create it (step 2).
- A button `action` that does not name the grid's `id` and an `<action>` declared inside that grid: the parent view fails to open with `GuiDevelopmentException` ("Can't find component" or "Can't find action"). A compile does not catch it.
- `list_create` or `list_edit` without `openMode=DIALOG`: the action navigates away from the parent view to the child view, and the child is no longer saved with the parent. Set `openMode=DIALOG`.
- A loader or query on the child container, such as a standalone `<collection class=...>` filtered by the parent: the dialog saves each child straight to the database, outside the parent's Save and Cancel, and a new child gets no parent reference (`ConstraintViolationException`). Nest a property-bound container (step 3).
- No `@ViewPolicy` for the child detail view: users of the role get access denied when they click "+", while tests run as admin pass. Grant it (step 5).

## Special cases

### When the parent shows a value computed from the children

Recalculate the value in the parent view from the child container's `CollectionChangeEvent`, skipping `REFRESH` (fired when the view loads the parent), with the same bean the save listener uses (`jmix-add-entity-event-listener/references/derived-from-children.md`, next to this skill's folder). The dialog's Save replaces the edited item in the container, so this one event covers adding, changing and removing a child.

```java
@Subscribe(id = "linesDc", target = Target.DATA_CONTAINER)
public void onLinesDcCollectionChange(final CollectionContainer.CollectionChangeEvent<OrderLine> event) {
    if (event.getChangeType() != CollectionChangeType.REFRESH) {
        getEditedEntity().setTotal(orderTotals.total(getEditedEntity()));
    }
}
```
