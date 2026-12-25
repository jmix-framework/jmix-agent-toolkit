---
name: jmix-create-enum
description: Create a Jmix enum for entity attributes with stable database ids and localization.
---

# Create Jmix Enum

Use this skill when an entity attribute has a fixed set of values.

## Steps

1. Look for the project's enum convention first, and match it instead of introducing a second scheme:

   ```bash
   grep -rn "extends EnumClass\|implements .*EnumClass" src/main/java
   ```

   A hit like `interface AppEnum extends EnumClass<String>` is a shared base interface, and the project's enums implement it instead of `EnumClass`: read **When the project's enums implement a shared base interface** below.
2. Create the enum in the `entity` package, implementing `io.jmix.core.metamodel.datatype.EnumClass<T>`, where `T` is the id type (`String` or `Integer`).
3. Give each constant a hardcoded stable id, never a display label, `ordinal()` or `name()` (unless the base interface already uses `name()`). Add a typed `fromId()` annotated with `@Nullable` from `org.jspecify.annotations`.
4. In the entity, declare the field with the id type, and convert in the getter and setter.
5. Add a Liquibase column of the id type: `varchar` for `String`, `int` for `Integer`.
6. Add a message key for every constant in all locale files, in the form `<package>/<EnumClass>.<CONSTANT>` (e.g. `com.company.app.entity/TransactionType.INCOME`). See `jmix-add-i18n-keys`.

## Enum Template

```java
import io.jmix.core.metamodel.datatype.EnumClass;
import org.jspecify.annotations.Nullable;

public enum TransactionType implements EnumClass<String> {
    INCOME("INCOME"),
    OUTCOME("OUTCOME");

    private final String id;

    TransactionType(String id) {
        this.id = id;
    }

    @Override
    public String getId() {
        return id;
    }

    @Nullable
    public static TransactionType fromId(String id) {
        for (TransactionType value : TransactionType.values()) {
            if (value.getId().equals(id)) {
                return value;
            }
        }
        return null;
    }
}
```

A constant may carry more constructor arguments and accessors beside the stable id. The metamodel does not see them, so they need no message key and appear in no fetch plan. Only the stable id is persisted, never a second field.

## Entity Mapping

```java
@Column(name = "TYPE", nullable = false, length = 50)
private String type;

public TransactionType getType() {
    return type == null ? null : TransactionType.fromId(type);
}

public void setType(TransactionType type) {
    this.type = type == null ? null : type.getId();
}
```

## Forbidden

- The entity field declared with the enum type (`@Enumerated`): the column stores `name()` or `ordinal()`, not the id, and a query with the enum as a parameter throws `IllegalArgumentException: You have attempted to set a value of type class java.lang.String for parameter ...` (Jmix passes the id, the mapping expects the enum). Declare the field with the id type.
- Different id types across `EnumClass<T>`, `getId()`/`fromId()`, the entity field and the Liquibase column (e.g. `EnumClass<Integer>` over a `varchar` column): HSQLDB tests pass, but on PostgreSQL every query filtering by the enum fails with `operator does not exist: character varying = integer`. Use one id type throughout.
- Message keys missing, or in the all-dots `FQCN.CONSTANT` form: the UI shows the raw `TransactionType.INCOME`. Use `<package>/<EnumClass>.<CONSTANT>` in every locale file.

## Special cases

### When the project's enums implement a shared base interface

Many codebases have a shared base interface that every enum implements, often with a default `getId()`. Implement that interface, not `EnumClass` directly, and follow its id scheme.

If its `getId()` returns `name()`, match that too. The `name()` ban in step 3 is about not introducing that scheme into a project that has no id convention yet. It is not a reason to make one new enum the only member of the family with a different id scheme.
