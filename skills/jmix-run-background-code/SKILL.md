---
name: jmix-run-background-code
description: Use when writing code that runs outside a user request, such as a Quartz or scheduled job, an @Async method, a startup runner, or an integration event listener. Such code has no authenticated user.
---

# Code that runs outside a user session

`DataManager` and every other secured Jmix API need an authentication in the
Spring `SecurityContext`. A UI or REST request has one (the logged-in user).
These entry points have none:

- a Quartz `Job`, a Spring `@Scheduled` method
- an `@Async` method: it runs on another thread, and the caller's security
  context is not propagated
- an `ApplicationRunner` / `CommandLineRunner` / startup `@EventListener`
  (`ApplicationStartedEvent`, `ApplicationReadyEvent`)
- a message or integration listener (JMS, Kafka, an inbound webhook processed
  off the request thread)

A task that a view starts through `UiAsyncTasks` or `BackgroundWorker` is not
one of these: read **When a view starts the task** below.

Without an authentication, the first `DataManager` call throws
`IllegalStateException: Authentication is not set. Use SystemAuthenticator in
non-user requests like schedulers or asynchronous calls.` The code compiles and
a green `./gradlew test` passes, because no test fires the scheduler; it fails
the first time the job really runs.

## `@Authenticated` on the entry method

`io.jmix.core.security.Authenticated` runs the annotated method as the system
user. Put it on the method the background thread enters: the Quartz job's
`execute`, the `@Scheduled` method, the `@Async` method. Keep the logic in a
service and the entry method a thin trigger:

```java
@Component
public class DailyReportJob {

    private final ReportService reportService;

    public DailyReportJob(ReportService reportService) {
        this.reportService = reportService;
    }

    @Scheduled(cron = "0 0 2 * * *")
    @Authenticated
    public void run() {
        reportService.generateDailyReports();   // runs as system
    }
}
```

Annotate the service method itself only when no view or REST code calls it:
every caller of an `@Authenticated` method runs it with system rights.

`@Authenticated` is applied by a Spring proxy, so it works on any instance
Spring creates (Quartz jobs included) and only on a call that comes from
another object. A self-call (`this.helper()`) or an object made with `new`
skips the proxy, and the annotation does nothing.

For a block inside a larger method, or to run as a named user, use
`io.jmix.core.security.SystemAuthenticator`: `runWithSystem(() -> ...)` /
`withSystem(() -> value)` run as system; `runWithUser(login, ...)` /
`withUser(login, ...)` run with that user's roles.

## Verify: a test that enters the path

A green `test` proves nothing here unless a test calls the background entry
point the way the scheduler does: on the Spring bean, with no authentication
around the call (no `AuthenticatedAsAdmin`, no `SystemAuthenticator`).
Authenticate only the data setup, with `systemAuthenticator.runWithSystem(...)`.
For an `@Async` method, wait for its effect before asserting. The test shape is
in `jmix-create-test` (`references/outside-user-session.md`).

## Forbidden

- `DataManager` (or any secured API) on a scheduler / `@Async` / startup /
  listener thread with no `@Authenticated` method and no `SystemAuthenticator`
  block: `Authentication is not set` the first time it really runs. Annotate
  the entry method.
- `@Authenticated` on a method reached by a self-call, or on an object created
  with `new`: the annotation is ignored, same exception. Put it on the method
  that the scheduler or another bean calls.
- `@Authenticated` on a method that a view, a `UiAsyncTasks` task or a
  `BackgroundWorker` task also runs: the user's action runs with system rights,
  past their roles. Annotate only the background entry method.
- A test that authenticates before calling the entry point, or calls it on an
  object it created with `new`: the suite is green and the production failure
  stays. Call the bean with no authentication.

## Special cases

### When a view starts the task

`UiAsyncTasks` and `BackgroundWorker` run the task as the user who started it,
so it needs no authentication; do not put `@Authenticated` on the methods it
calls. The `UiAsyncTasks` timeout (`jmix.ui.async-task.default-timeout-sec`,
300 seconds by default) completes the result with a `TimeoutException` but does
not stop the task.
