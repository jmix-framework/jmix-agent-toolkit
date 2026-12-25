# Add-on that owns persistent entities

Part of `jmix-create-liquibase-changelog`. Read this when you add a Jmix add-on that owns persistent entities.

Adding the add-on dependency does not make its module changelog reachable from a
root changelog that lists module changelogs explicitly, and the application's
`<includeAll>` does not cover changelogs packaged in add-on JARs. Find the add-on's
changelog resource, usually `/io/jmix/<addon>/liquibase/changelog.xml` (confirm the
actual path in the add-on JAR), and add an explicit `<include>` to the root
`changelog.xml` next to the other module includes. For example, the Audit add-on
requires:

```xml
<include file="/io/jmix/audit/liquibase/changelog.xml"/>
```

After startup, verify that the add-on tables exist and use a feature that needs
them, and search the complete startup log for missing-schema errors (`does not
exist`). A green `test` does not prove that the add-on schema was created when no
test accesses its tables: some add-ons log the missing-table error and let the
application keep running with the feature unavailable.
