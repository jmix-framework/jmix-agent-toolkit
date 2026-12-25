# Limits on which rows a user can see or change

Part of `jmix-create-resource-role`. Read this when the requirement limits which rows a user can see or change.

A resource role grants what the user can do; a row-level role restricts which
rows. Put row rules in a separate interface annotated with `@RowLevelRole`:
`@JpqlRowLevelPolicy` (a `where` on `{E}`, with `:current_user_*` parameters)
filters reads in the database; `@PredicateRowLevelPolicy` checks loaded entities
in memory and covers CREATE, UPDATE and DELETE. Syntax and examples: jmix-docs,
Security > Row-level Roles.

**Row-level policies are joined with AND** — JPQL conditions and predicates alike,
across all the user's row-level roles. A user with both "own orders" and
"department orders" sees only their own. Assign only the wider role, or write one
role whose condition contains the `or`; check seed role assignments too.

A JPQL policy affects only the root entity of a loaded graph. If the entity is
also loaded as a collection inside another entity's graph, also define a
`@PredicateRowLevelPolicy` for it.

An UPDATE predicate is checked against two states of the entity.
`StandardDetailView` and the list `EditAction` check the entity as loaded, to
decide whether the view (or the child dialog) opens read-only. The data store
checks the entity as it is being saved, with the user's changes applied. So a
predicate on a field the same user changes in that save judges the new value: an
`Order` predicate `status == DRAFT` lets the owner edit a draft, then denies, with
`AccessDeniedException`, the owner's own save that moves the order to SUBMITTED.

- Put ownership in the predicate (the requester is the current user); it does not
  change during the save.
- Keep status rules for the entity itself in the service or the view.
- A status rule fits child entities that the transition does not touch, for
  example `OrderLine` changes allowed only while the parent `Order` is a draft.
  Then save the user's pending line edits before the status change, in a separate
  save: in one save the changed lines are checked against the parent's new status
  and denied.
