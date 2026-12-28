---
name: jmix-verify-bootrun
description: Use when Gate 2 (gradle test) fails, and for Gate 3, which opens every view you created or changed with a @UiTest and, when a browser tool is connected, walks views and roles in a browser.
---

# Gate 2 (tests) and Gate 3 (render)

## Gate 2 — tests pass

1. Check whether an application from this checkout is running: a `bootRun`
   or `java` process started from this directory. A held port alone may
   belong to another application. If one is running, read **When an
   application from this checkout is already running** first.
2. Run `./gradlew --no-daemon test`. In a composite project, use the task
   paths from **Gradle tasks in a composite project** in the `jmix` skill.
   It passes only with `BUILD SUCCESSFUL`, no failed tests, and tests that
   actually ran: `Tests run: 0` is not a pass.
3. If it fails, read **When Gate 2 fails**.

A green Gate 2 proves that the existing tests pass. It does not open your
views, use your roles, or run code outside a user request
(`jmix-run-background-code`). When you add a code path that nothing calls yet,
add the caller — a test or a render walk — or report the path as unverified.
Never write "all gates passed" for a path no gate entered.

## Gate 3 — render

Required for every view or role you created or changed.

1. For each view, write a minimal `@UiTest` that opens the view
   (`jmix-create-test`) and run it. A view whose descriptor is empty, broken,
   or not found fails only when it opens; `test` stays green without it.
2. Check the connected tools for a browser tool; if one is listed by name
   only, load it with your tool search. If there is one, also walk each view
   and role in the browser: first read `references/browser-walk.md` in this
   skill's folder.

If a view has no passing `@UiTest`, report `render NOT verified: <view>`. If no
browser tool is connected or the walk could not run, report the browser walk
as not done for each view and role, and why.

## Forbidden

- Calling a test that went red after your change "pre-existing", or reporting
  a red test you cannot explain as a footnote instead of a blocker. If the
  suite passed before your change, your change broke it: fix it.
- Overwriting the jars of a running application, starting a second instance, or
  stopping the owner's application without the owner's approval.
- Deleting `.jmix/conf/` while an application from this checkout is running, or
  without the owner's approval when `build.gradle` sets
  `confDirCleanupEnabled = false`.
- Editing `application.properties` for a walk (another database, Actuator).
- Leaving an application you started running after the walk.

## When Gate 2 fails

The console shows only the exception class and line of each `Caused by`
(`RuntimeException at HikariConfig.java:510`). Read the messages in the JUnit
XML first:

```bash
rg -n -C 3 "Failed to load driver class|Caused by" build/test-results/test/*.xml
```

- **`Failed to load driver class org.hsqldb.jdbc.JDBCDriver`** while
  `src/test/resources/application-test.properties` configures HSQLDB: the test
  runtime lacks the driver. Add `testRuntimeOnly 'org.hsqldb:hsqldb'` to
  `build.gradle` and run again. Do not change the test datasource.
- **Tests see older code than the source**: `Component with id '…' not found`
  for a component the descriptor declares, a `@Subscribe` target that is not
  found, or the same class name on both sides of a cast
  (`OrderDetailView cannot be cast to OrderDetailView`, "to be an instance of X
  but was instance of X"). IDE hot deploy left descriptors or classes in
  `.jmix/conf/`; Jmix loads them before the classpath, in tests too, and
  `test` does not remove the directory. Delete `.jmix/conf/` and run again.
  When you may not delete it (see **Forbidden**), leave it as it is and run the
  tests with an empty directory instead:
  `JMIX_CORE_CONF_DIR=<empty temp dir> ./gradlew --no-daemon test`.
- **`NoSuchViewException` in every UI test**: `menu.xml` names a view id that
  is not registered. Check the `@ViewController` id, and that the class's
  `package` line matches its directory under the application's package.

On the first run in a freshly generated project, read the XML and the build
dependencies before deciding whether your change caused the failure.

## When an application from this checkout is already running

- Before rebuilding, check whether it holds this checkout's output jars open;
  replacing them can cause ZIP or resource read failures. Agree on a stop,
  rebuild, and restart with its owner, or build into separate outputs.
- For Gate 3, use its base URL and port as given, and confirm that it serves
  the code you are verifying. If it shows older code than the tests (a
  component or `@Subscribe` target not found, archive read failures after a
  rebuild), it needs a restart: `bootRun` deletes `.jmix/conf/` first (Jmix's
  `cleanConf` task) unless `confDirCleanupEnabled = false`. Without the
  owner's approval for the restart, report the browser check as unverified.
  Report that the gate did not start the application.

## When the deliverable includes a container image

Read `references/container-image.md` in this skill's folder before you verify
file uploads or the image's file permissions.
