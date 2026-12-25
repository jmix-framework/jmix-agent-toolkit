---
name: jmix-create-entity
description: Create or change a persistent Jmix JPA entity and its required surrounding artifacts.
---

# Create Persistent Entity

Use this skill when adding or changing a database-backed Jmix entity. Annotation details
not covered here (auditing, soft delete, calculated attributes, data stores, composition
basics) are in the Jmix docs, Data Model section.

## Steps

1. Create or update the Java entity in `src/main/java/<base-package>/entity`. Changing an
   existing entity: first read `references/widening.md`.
2. `@JmixEntity`, `@Entity`, `@Table`. `@Embeddable` or JPA inheritance: first read
   `references/embeddable-inheritance.md`.
3. Id: see **Id strategy**. Extending a framework base class: first read
   `references/framework-superclass.md`.
4. `@Version`, and `@InstanceName` on a stable human-readable field or method.
5. Columns with the exact `nullable`, `length`, `precision`, `scale` from the requirements;
   check each name (**Column names**).
6. Relationships are `FetchType.LAZY`; a required reference is written as in **Required
   references**. Parent or child in an aggregate: first read `references/composition.md`.
   A column or column set that must be unique: first read `references/unique-columns.md`.
7. Liquibase changelog: `jmix-create-liquibase-changelog`. Message keys: `jmix-add-i18n-keys`.
8. Before finishing, run the **Constraint audit** and check the change against **Forbidden**.

Match the project's accessor style: Lombok `@Getter @Setter` works if the other entities use it.

## Entity template

```java
@JmixEntity
@Table(name = "CUSTOMER")
@Entity
public class Customer {
    @JmixGeneratedValue
    @Column(name = "ID", nullable = false)
    @Id
    private UUID id;

    @Version
    @Column(name = "VERSION", nullable = false)
    private Integer version;

    @InstanceName
    @Column(name = "NAME", nullable = false, length = 100)
    private String name;

    // getters and setters
}
```

## Id strategy

Decide before writing the `@Id` field; it is expensive to change once rows exist. Use the
project's existing id strategy; with no entities yet, a generated UUID.

- **Generated surrogate** (the template): Jmix assigns the id on `DataManager.create()`. With
  a `Long`/`Integer` field, `@JmixGeneratedValue` takes ids from the sequence
  `seq_id_<entity name>`, or from `sequenceName = "..."`; Jmix creates either on first use.
  The column is `bigint`/`int`.
- **Assigned natural key**: the id comes from outside and must be preserved (a mirrored
  external id that users and integrations refer to, or that a sync upserts by). No
  `@JmixGeneratedValue`; the writer calls `setId(...)` after `dataManager.create(...)`.
  If the external value only needs to be unique, use a generated id plus a unique column.

## Column names

Targeted dialects disagree on reserved words, and HSQLDB (the usual test store) accepts
SQL-standard keywords as identifiers, so a green suite proves nothing for production.

- **PostgreSQL:** `select catcode from pg_get_keywords() where word = '<lower-case name>'`;
  `reserved` cannot be an identifier. `END` is reserved; `START`, `LANGUAGE`, `TEXT`, `TYPE`
  and `NAME` are fine.
- Common offenders: `end`, `order`, `user`, `group`, `desc`, `references`. Rename the column,
  not the attribute: keep the requested attribute name and set `@Column(name = ...)`; the Jmix
  samples use a trailing underscore (`END_`).

## Required references

```java
@NotNull
@JoinColumn(name = "CUSTOMER_ID", nullable = false)
@ManyToOne(fetch = FetchType.LAZY, optional = false)
private Customer customer;
```

`@NotNull` and `optional = false` make it mandatory in the metamodel; `nullable = false`
declares the FK column NOT NULL and must match the changelog.

## Required-field defaults

A required field whose default the requirements define ("defaults to X", "set on create")
gets it at the entity layer, so a bare `DataManager.create()` + `save()` succeeds:

- constant → field initializer (`private Integer quantity = 0;`);
- computed at creation → `@PostConstruct` method (`jakarta.annotation`; runs on
  `DataManager`/`Metadata`/`DataContext` create, not on `new`);
- recomputed on every save, or depending on other entities → `EntitySavingEvent` listener
  (`jmix-add-entity-event-listener`). Timestamps of the last change are the audit
  annotations, not a listener.

A required field the user enters gets no default.

## Constraint audit

`compileJava` does not build the schema, so Java/DDL differences are silent. Compare the
entity with the changelog:

- `nullable` / `@NotNull`, FK nullability;
- effective `length`: a 255 column omits `length` in `@Column` (its default) while the
  changelog spells `varchar(255)`;
- `precision` and `scale` written on both sides;
- unlimited text uses the project's long-text pattern (usually `@Lob`), no invented length;
- enum id values and column type; indexes and unique constraints; required-field defaults.

## Forbidden

- `new Customer()`: id, `@PostConstruct` and defaults are not initialized. Use
  `dataManager.create(...)` / `metadata.create(...)`.
- `@Data`, `@EqualsAndHashCode` or `@ToString` on an entity: they replace identity semantics
  and touch lazy references. Plain `@Getter @Setter` is fine.
- `@JmixGeneratedValue` on an assigned natural key: Jmix overwrites the source system's id.
- `${uuid.type}` for a `Long`/`Integer` id column: use `bigint`/`int`.
- A column name reserved in any targeted dialect: HSQLDB tests pass, production DDL fails.
- A required `@ManyToOne` without all three of `@NotNull`, `optional = false`,
  `@JoinColumn(nullable = false)`, including a composition child's back reference.
- A required default set only in the detail view (`InitEntityEvent`), a UI controller, or a
  service method: programmatic `DataManager.save()` hits `@NotNull`. Also not in an
  `EntityChangedEvent` listener: it fires after the insert.
- An index in the changelog but not in `@Table(indexes = …)`, or the reverse: nothing fails,
  but Studio's changelog generation treats the entity as the source of truth. Exception: a
  soft-deleted entity's unique key (`references/unique-columns.md`).
- An `@InstanceName` method or calculated property without `@DependsOnProperties` for every
  attribute it reads (unfetched attribute at runtime), or reading a referenced entity's
  attributes beyond its instance name.
- `precision`/`scale` missing on either side: both default to 0.
- Initializing a collection field (`= new ArrayList<>()`): Jmix uses
  `NotInstantiatedList`/`Set` for unfetched collections.
- Native SQL over a soft-deleted table without `DELETED_DATE is null`: it returns deleted
  rows; only JPQL and `DataManager` are filtered.
- Saving a reference to a soft-deleted row without the hint in **Special cases**: it fails
  with a misleading "not marked cascade PERSIST" error.
- Widening an existing entity by changing its id, `@Table`, `@Version` or existing columns, or
  with a second `createTable` (`references/widening.md`).
- An entity extending a framework `@MappedSuperclass` that redeclares `@Id`/`@Version`, or a
  changelog missing the superclass's columns (`references/framework-superclass.md`).
- `TABLE_PER_CLASS` inheritance; casting a base-class load result and reading a subclass
  attribute (`references/embeddable-inheritance.md`).
- A plain unique index on a soft-deleted entity, including one only for the HSQLDB test
  database: deleted rows keep the value taken. With PostgreSQL in production, also not the
  docs' MySQL/HSQLDB pattern (a `DELETED_DATE_NN` column) (`references/unique-columns.md`).

## Special cases

### When a saved reference may point to a soft-deleted row

The soft-delete filter also applies to writes. If such a reference is legal in the model (a
child that stays under a deleted parent), save with the hint:

```java
dataManager.save(new SaveContext()
        .setHint(PersistenceHints.SOFT_DELETION, false)
        .saving(entity)
        .setDiscardSaved(true));
```

### When the entity has a file attribute

`io.jmix.core.FileRef` field, converter applied automatically:
`@Column(name = "SCAN_FILE", length = 1024) private FileRef scanFile;` and `varchar(1024)` in
the changelog.

### When a field uses `@PropertyDatatype`

The datatype class's `@Ddl` also declares an SQL type. Check that it matches the `@Column`
and the changelog, and review generated migrations for unintended precision or scale changes.
