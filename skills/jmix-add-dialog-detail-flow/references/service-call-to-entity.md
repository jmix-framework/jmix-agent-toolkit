# Service-call button that must create an entity

Part of `jmix-add-dialog-detail-flow`. Read this when a service-call button must create an entity instead.

Remove the input dialog and open the detail dialog directly from the button, as in the skill's template; do not chain the input dialog before it. "Open the X detail view from the button" means no `InputDialog`, no `MessageDialog` and no service call before the dialog opens: a UI test that clicks the button expects a `StandardDetailView` at once, and casting an `InputDialog` to `StandardDetailView` throws `ClassCastException`.

Do not keep the direct service update when the domain now requires creating an entity record. The detail view collects the scalar attributes, the entity is created on save, and a side effect (for example an `EntityChangedEvent` listener, see `jmix-add-entity-event-listener`) performs any derived update.
