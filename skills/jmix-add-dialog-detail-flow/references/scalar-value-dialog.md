# Button that collects a scalar value for a service call

Part of `jmix-add-dialog-detail-flow`. Read this when the button collects a scalar value for a service call.

Use the Jmix input dialog, not a raw Vaadin dialog: `Dialogs.createInputDialog(this)` with `InputParameter` parameters, `DialogActions.OK_CANCEL` and a close listener that acts on `DialogOutcome.OK` (jmix-docs: *Dialogs*, input dialog). In the close listener, call the service with the entered value and reload the affected loaders.
