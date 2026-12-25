# Child grid filtered by the master grid selection

Part of `jmix-add-dialog-detail-flow`. Read this when a child grid shows the rows of the selected master row, or you add a selection listener to the master grid.

Bind the child loader to the master container. The selected row is the container's current item, and `<dataLoadCoordinator auto="true"/>` reloads the child loader on every selection change and clears it when nothing is selected:

```xml
<loader id="orderLinesDl" readOnly="true">
    <query><![CDATA[select e from OrderLine e where e.order = :container_ordersDc]]></query>
</loader>
```

The parameter is the item itself. Never append `.selected`: `:container_ordersDc.selected` throws `DevelopmentException: Parameter 'container_ordersDc' is not used in the query` at the first selection.

The coordinator never loads a loader whose query has only a manual parameter (`:order`, not `:container_*` / `:component_*`): load it from the selection listener. Compare the entity-valued property to the entity (`e.order = :order`; a UUID value throws `IllegalArgumentException`) or the id to the id (`e.order.id = :orderId`). `load()` with the parameter unset or removed throws `IllegalStateException: Query argument order not found ...`, so clear the container when nothing is selected:

```java
@Install(to = "ordersDataGrid", subject = "selectionListener")
private void ordersDataGridSelectionListener(final SelectionEvent<DataGrid<Order>, Order> event) {
    Order order = ordersDataGrid.getSingleSelectedItem();
    if (order == null) {
        orderLinesDc.getMutableItems().clear();
        return;
    }
    orderLinesDl.setParameter("order", order);
    orderLinesDl.load();
}
```

The installed selection listener takes the `SelectionEvent` (`com.vaadin.flow.data.selection.SelectionEvent`); a no-argument method throws `UnsupportedOperationException: InstalledProxyHandler does not support method ...` at the first selection.
