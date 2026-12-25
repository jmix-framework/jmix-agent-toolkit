# Records that open in read mode

Part of `jmix-create-detail-view`. Read this when the task says records open in read mode.

"Records open in read mode" is set on the list side: open action `list_read` instead of
`list_edit`; new entities still open writable through `list_create`.

- On Jmix 3.1 and later, `list_read` opens the entity's read view (`<Entity>.read`, a
  `StandardReadView`) when one exists. Create one only when the task asks for a separate
  read-only layout.
- Without a read view, `list_read` opens the detail view with read-only fields. The detail
  descriptor stays a normal writable one, with `detail_saveClose` and editable fields.
