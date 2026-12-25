---
name: jmix-create-resource-role
description: Create or update Jmix resource and row-level roles and role assignments — entity, attribute, view, menu, and specific policies, UI login permission, "own records / only in status X" edit rules, and the CREATE-implies-MODIFY rule.
---

# Create Resource Role

Use this skill when adding or changing Jmix security access.

Resource roles are additive, with no deny policy: if any assigned resource role
grants access, the user has it. Narrow access by granting less, or with a
row-level role.

## Steps

1. List every entity the role touches, including the ones it only reads (for
   example the targets of reference fields in its forms).
2. For each entity, re-read the requirement and choose the `@EntityPolicy`
   actions from its exact wording (**Requirement wording → policy actions**).
   If the requirement limits which rows a user sees or edits ("own records",
   "only in status X", "own department"), first read `references/row-level.md`
   in this skill's folder.
3. Pair every `@EntityPolicy` with an `@EntityAttributePolicy`. Apply
   **CREATE implies MODIFY**.
4. List in `@ViewPolicy` every view the role can open: list views, detail views,
   and detail views opened only as dialogs. The detail view of a `composition`
   child opens as a dialog from the parent's detail view: list it in `@ViewPolicy`
   of every role that can edit the parent, and keep it out of `@MenuPolicy`.
5. Add `@MenuPolicy` for the views opened from the menu, using the item ids from
   `menu.xml` (**Menu policies**). Views that are not menu entries (detail views,
   dialogs) get no `@MenuPolicy`.
6. For role assignments in seed changelogs, `ROLE_TYPE` (`RoleAssignmentRoleType`
   in code) is `resource` for a resource role and `row_level` for a row-level
   role. A wrong type is ignored without an error: a row-level role assigned as
   `resource` restricts nothing.
7. If any service, listener, scheduled job, or custom controller runs under the
   role's session and writes entities (including side effects on another entity
   when a record is saved), read **When code outside the UI saves entities for
   the role's users** below.

## Role example: read and create only

Take the actions from **Requirement wording → policy actions**, not from this
example. All policy annotations go on methods of the role interface (they are
`@Target(METHOD)`), never on a view controller, and name their arguments:
`@ViewPolicy(viewIds = ...)`, `@MenuPolicy(menuIds = ...)` (there is no `value()`).

```java
import io.jmix.security.model.EntityAttributePolicyAction;
import io.jmix.security.model.EntityPolicyAction;
import io.jmix.security.role.annotation.EntityAttributePolicy;
import io.jmix.security.role.annotation.EntityPolicy;
import io.jmix.security.role.annotation.ResourceRole;
import io.jmix.securityflowui.role.annotation.MenuPolicy;
import io.jmix.securityflowui.role.annotation.ViewPolicy;

@ResourceRole(name = "Employee", code = EmployeeRole.CODE)
public interface EmployeeRole {
    String CODE = "employee";

    @EntityAttributePolicy(entityClass = OrderRequest.class,
            attributes = "*",
            action = EntityAttributePolicyAction.MODIFY)   // MODIFY, not VIEW: the role creates
    @EntityPolicy(entityClass = OrderRequest.class,
            actions = {EntityPolicyAction.READ, EntityPolicyAction.CREATE})
    void orderRequestEntity();

    @ViewPolicy(viewIds = {
            "OrderRequest.list",
            "OrderRequest.detail"
    })
    @MenuPolicy(menuIds = "OrderRequest.list")
    void orderRequestScreens();
}
```

## Requirement wording → policy actions

| Requirement wording (about an entity)           | EntityPolicyAction         |
|-------------------------------------------------|----------------------------|
| "view only", "read only"                        | `READ`                     |
| "view and create", "create only"                | `READ`, `CREATE`           |
| "view, edit"                                    | `READ`, `UPDATE`           |
| "view, create, delete" (no update)              | `READ`, `CREATE`, `DELETE` |
| "full CRUD", "manage", "all operations"         | `ALL`                      |
| "cannot be updated", "immutable"                | do not include `UPDATE`    |
| "cannot be deleted"                             | do not include `DELETE`    |
| "cannot be updated or deleted"                  | `READ`, `CREATE` only — even for managers |

`ALL` includes `UPDATE` and `DELETE`: never use it when either is forbidden.

## CREATE implies MODIFY

If a role grants `EntityPolicyAction.CREATE` on an entity, its
`@EntityAttributePolicy` for the editable fields must be
`EntityAttributePolicyAction.MODIFY`, never `VIEW`, in every role, even when the
entity cannot be updated or deleted after creation (`READ` + `CREATE` only). An
attribute with only `VIEW` cannot be modified, so a `CREATE + VIEW` user gets a
create form whose fields are all read-only.

If some attributes must stay read-only at creation (for example generated audit
fields), leave them out of the `attributes` list or give that subset a second
`VIEW` policy — not a blanket `VIEW` on `*`.

## Menu policies

Grant the `<item>` ids from `menu.xml`: an item's `id`, or its `view` when it has
no `id`. Granting the enclosing `<menu id="...">` group id does not grant its
items.

```xml
<menu id="sales" title="msg://menu.sales">
    <item view="Customer.list"/>
    <item id="orders" view="Order.list"/>
</menu>
```

```java
@MenuPolicy(menuIds = {"Customer.list", "orders"})
```

To assert a permission in a test, inject `AccessManager`, call
`applyRegisteredConstraints(...)` on a context, then read it: `CrudEntityContext`
(`isCreatePermitted()`, `isUpdatePermitted()`, ...), `EntityAttributeContext`
(`canModify()`), `UiShowViewContext` (`isPermitted()`).
A `@UiTest` that navigates to a view as the role's user does not check view
policies, so assert them this way.

## Forbidden

- `CREATE` with a `VIEW` attribute policy (or no `MODIFY`) on editable fields, in
  any role: the create form opens with every field read-only. Use `MODIFY`.
- `UPDATE` for an entity described as "immutable" or "cannot be updated";
  `UPDATE` or `DELETE` (or `ALL`) for one described as "cannot be updated or
  deleted" or "create only", even in the manager role.
- View policies only for list views while create/edit or composition dialogs use
  detail views: the role compiles, and opening the detail view fails (a dialog
  throws `AccessDeniedException` when the user clicks "+" or "Edit"). List every
  detail view id.
- A menu policy for the parent `<menu>` group when the user needs its items: the
  items stay hidden. Grant the item ids.
- A seed role assignment with the wrong `ROLE_TYPE`: ignored without an error.
- Two row-level roles narrowing the same entity on one user, unless the
  intersection is intended (seed assignments included): row-level policies are
  joined with AND (`references/row-level.md`).

## Special cases

### When code outside the UI saves entities for the role's users

Any service, listener, scheduled job, or custom controller running under the
role's session, including side effects on another entity when a record is saved.

- Make sure the operation has the permissions it needs on every entity it writes,
  or run it through an appropriate trusted service path.
- Attribute policies are enforced by Flow UI value bindings, grid columns, and
  `EntitySerialization`, not by `DataManager`. The data layer checks only
  entity-level and row-level rules, so such code persists an attribute the role
  was never granted, with no error. Guard the non-granted attributes in that code
  yourself.
