# Unique columns

Part of `jmix-create-entity`. Read this when a column or a set of columns must be unique.

Declare it in the entity and in the changelog with the same name on both sides:

- one column: `@Index(name = "IDX_DEPARTMENT_ON_NAME", columnList = "NAME", unique = true)` in
  `@Table(indexes = …)` and `<createIndex … unique="true">`;
- several columns: `@Table(uniqueConstraints = @UniqueConstraint(name = "UK_ORDER_LINE",
  columnNames = {"ORDER_ID", "PRODUCT_ID"}))` and `<addUniqueConstraint … constraintName="UK_ORDER_LINE"/>`.

`@Column(unique = true)` is not read by Jmix or Studio.

**Soft-deleted entity.** A plain unique index also counts deleted rows, so a value stays
taken after its row is soft-deleted. Follow the Jmix docs, Data Model → Soft Deletion →
"Unique Constraints": on PostgreSQL a `@UniqueConstraint` on the entity paired with a partial
unique index (`where DELETED_DATE is null`) of the same name in the changelog, and no `@Index`.
Give the partial index `dbms="postgresql"`. For the HSQLDB test database add no unique index
(a non-unique one is fine): HSQLDB has no partial indexes, and a plain unique index keeps
deleted names taken. The tests then don't enforce the uniqueness; that is expected. The
docs' MySQL/HSQLDB pattern (a `DELETED_DATE_NN` column in the unique key) is only for a
production database of that kind, not for PostgreSQL.
