---
name: jmix-add-dialog-detail-flow
description: Open a Jmix entity detail view from a button/action and refresh related data after save.
---

# Add Dialog Detail Flow

Use this skill when a button or action should create or edit an entity in a modal detail view, or collect a small scalar value through a Jmix input dialog. For parent-owned children edited inside the parent's own detail view via a property-bound `<collection property=...>` container (no query loader), use `jmix-create-composition-detail-view` instead.

## Steps

1. Decide what the button does. If it only collects a scalar value for a service call and creates no entity, first read `references/scalar-value-dialog.md` in this skill's folder. If it now collects a value and calls a service but must create an entity instead, first read `references/service-call-to-entity.md` in this skill's folder. Otherwise continue with the next steps.
2. Type the button handler parameter as `ClickEvent<JmixButton>` (see Forbidden).
3. Open `DialogWindows.detail(this, Entity.class).newEntity()` or `.editEntity(entity)` as in the template. `.withInitializer(...)` sets the parent and default fields of a new entity.
4. In `.withAfterCloseListener(...)`, reload every affected loader after `StandardOutcome.SAVE`. A view that ran `save()` and then closes with Close also reports `SAVE`. Reload after `DISCARD` too when the opened view can write and then close with it: it deletes its own entity and calls `closeWithDiscard()`, or the user discards later edits after a `save()`.
5. A plain `DialogWindows.detail(...)` writes to the database on Save; a later Cancel on the opening view does not undo it. If Save must wait for the opening view's Save, or you pass `withContainer`, `withField` or `withParentDataContext`, first read `references/deferred-save.md` in this skill's folder.
6. If a child grid shows the rows of the selected master row, or you add a selection listener to the master grid, first read `references/child-grid-filter.md` in this skill's folder.
7. If the dialog must close on Escape, add `@DialogMode(closeOnEsc = true)` (`io.jmix.flowui.view.DialogMode`) to the opened view's class: a view opened with `DialogWindows` ignores Escape by default. Escape then closes it with the default action (`CLOSE`), so a detail view still asks about unsaved changes.
8. Make sure the opened detail view exists and roles have its `@ViewPolicy` (see `jmix-create-detail-view` and `jmix-create-resource-role`).

## Template

A new child of the selected master row; for an existing entity use `.editEntity(entity)` and no initializer.

```java
@Autowired
private DialogWindows dialogWindows;
@ViewComponent
private DataGrid<Order> ordersDataGrid;
@ViewComponent
private CollectionLoader<OrderLine> orderLinesDl;

@Subscribe("createLineButton")
public void onCreateLineButtonClick(final ClickEvent<JmixButton> event) {
    Order order = ordersDataGrid.getSingleSelectedItem();
    if (order == null) {
        return;
    }
    dialogWindows.detail(this, OrderLine.class)
            .newEntity()
            .withInitializer(line -> line.setOrder(order))
            .withAfterCloseListener(closeEvent -> {
                if (closeEvent.closedWith(StandardOutcome.SAVE)) {
                    orderLinesDl.load();
                }
            })
            .open();
}
```

## Forbidden

- A button click handler typed `ActionPerformedEvent` or `Component` instead of `ClickEvent<JmixButton>` (`io.jmix.flowui.kit.component.button.JmixButton`). It compiles, then: with `@Install(to = "button", subject = "clickListener")`, the click throws `IllegalArgumentException: argument type mismatch`; with `@Subscribe` and `ActionPerformedEvent`, the view does not open (`DevelopmentException: Target JmixButton does not support event type ActionPerformedEvent`); with `@Subscribe(subject = "clickListener")` and `Component`, the click silently does nothing. Fix the handler type, not the dialog code. `ActionPerformedEvent` is for action handlers (`@Subscribe("grid.actionId")`).
- A raw Vaadin `Dialog` for entity create/edit or scalar input: use `DialogWindows` or `Dialogs.createInputDialog`.
- An `InputDialog` / `MessageDialog` / service call before the detail dialog when the button should open the detail view directly (`references/service-call-to-entity.md`).
- Refreshing a grid with `getDataProvider().refreshAll()` instead of reloading its loader: the grid keeps showing the old instances.
- Child-grid loader mistakes (`references/child-grid-filter.md`): `:container_ordersDc.selected`, an entity-valued property compared to a UUID parameter, `load()` with a manual parameter unset or removed, a no-argument installed `selectionListener`. Each throws, at the first selection or load.
