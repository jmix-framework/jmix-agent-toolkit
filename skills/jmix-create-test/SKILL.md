---
name: jmix-create-test
description: Create or update Jmix unit, integration, UI integration, or end-to-end tests for services, entity listeners, security behavior, views, fragments, and persistence workflows.
---

# Create Test

## Steps

1. Choose the smallest test type that proves the behavior: plain JUnit for logic without Spring/Jmix services, `@SpringBootTest` for services, DataManager persistence, entity listeners, security, and transactions. If the tests are written in Kotlin, read **When the tests are written in Kotlin** below.
2. Use `@UiTest` with `FlowuiTestAssistConfiguration` for Flow UI controller/component behavior without a browser. This includes the minimal test that opens each created or changed view for Gate 3 of `jmix-verify-bootrun`; write it even when the view is also walked in a browser. First read `references/ui-test.md` in this skill's folder. If the test checks grid columns or form fields hidden by security, also read `references/ui-test-hidden-by-security.md` in this skill's folder.
3. Use end-to-end browser tests (Masquerade, see "End-to-end UI Tests" in the Jmix docs) only for real browser behavior: routing, login, theme, or Vaadin client-side interactions.
4. Create test data through `DataManager.create()` and `DataManager.save()`, with unique values.
5. Set authentication with the project's `AuthenticatedAsAdmin` extension or `SystemAuthenticator`. If the code under test runs on a scheduler, `@Async`, or application event listener path, first read `references/outside-user-session.md` in this skill's folder.
6. Remove every persistent record the test created in `@AfterEach`, as in the pattern below. If an entity has `@DeletedDate`/`@DeletedBy`, read **When the test removes a soft-deletable entity** below.
7. Mock external systems at the boundary; prefer `@MockitoBean` on Spring Boot 3.4+ projects and follow the project's existing compiled pattern otherwise.
8. Run the test class with the runner that owns it (Gradle for JVM tests, the project's own command for a separate browser suite), twice back-to-back. A second green run shows there are no leftover rows and no dependence on data from other tests.
9. Before finishing, check the tests against **Forbidden** below.

Before typing any Jmix/Vaadin symbol you didn't copy from this project's `src` — a class, enum constant, action id, component, or event inner-class — verify it with `jmix-verify-api-symbol`.

## Integration test pattern

```java
@SpringBootTest
@ExtendWith(AuthenticatedAsAdmin.class)
class CustomerServiceTest {
    @Autowired
    private DataManager dataManager;

    @Autowired
    private CustomerService customerService;

    // saved entities, parents before children; removed in reverse order
    private final List<Object> cleanup = new ArrayList<>();

    @Test
    void findsCustomerByEmail() {
        String email = "customer-" + UUID.randomUUID() + "@test.com";
        Customer customer = dataManager.create(Customer.class);
        customer.setEmail(email);
        cleanup.add(dataManager.save(customer));

        assertThat(customerService.findByEmail(email)).isPresent();
    }

    @AfterEach
    void tearDown() {
        // reload by id: the code under test may have saved the entity again
        for (int i = cleanup.size() - 1; i >= 0; i--) {
            dataManager.load(Id.of(cleanup.get(i))).optional().ifPresent(dataManager::remove);
        }
        cleanup.clear();
    }
}
```

The test database is shared by every test class and kept between runs. The project template's test datasource is a file (`jdbc:hsqldb:file:.jmix/hsqldb/<app>_test`), and an in-memory URL with a fixed name (`jdbc:hsqldb:mem:<name>`) is shared by every `@SpringBootTest` context in the JVM. Rows that any test leaves, even a test that only reads, are seen by later tests and later runs.

## Security tests

Run the code under test as the user whose roles matter: `systemAuthenticator.withUser(username, () -> customerService.findByEmail(email))`, with a test user that has the role assignments.

- Row-level rules: load data as the user and assert which rows come back. A permission API such as `SecureOperations` proves only that a policy exists.
- View access: `@UiTest` navigation does not check view policies, so a test that opens a view as the user passes even when the role lacks the view. Check the policy as that user:

```java
UiShowViewContext context = new UiShowViewContext("Order.detail");   // io.jmix.flowui.accesscontext
accessManager.applyRegisteredConstraints(context);                    // @Autowired AccessManager
assertThat(context.isPermitted()).isTrue();
```

## Forbidden

Each line names the mistake and what to do instead.

- `@Transactional` on test classes/methods: it rolls back writes, so `@AfterEach` cleanup of committed entities and running the test twice back-to-back both stop working.
- `@MockBean` (deprecated since Spring Boot 3.4) in a project where `@MockitoBean` is available.
- `new Entity()` or constructor-created Jmix entities in persistence tests. Use `dataManager.create()`.
- An unregistered anonymous or local subclass of a Jmix entity as a fixture: it stays on the test classpath, and Jmix metadata discovery in another test fails with a missing metaclass, even when the fixture's own test passes. To test a missing-handler branch, vary the injected registry or collaborator list with an existing entity type. A really new subtype is registered through the test configuration and checked by the full suite on a fresh context.
- Removing the saved instance in cleanup: the code under test (a service, an entity listener) may have saved it again, so its version is stale and `remove` throws an optimistic-lock exception. Reload by id, then remove.
- Deleting parents in `@AfterEach` before the child rows that reference them: the constraint violation in teardown is reported against the test. Check the order again when a new FK is added to an entity that existing cleanup already covers.
- `dataManager.remove` as the only cleanup of a soft-deletable entity: the row stays. See **When the test removes a soft-deletable entity**.
- An idempotency test that expects a fresh precondition between its two calls: the database is shared. Set up explicitly the precondition that the code under test checks.
- Comparing a reloaded date-time with an original from `now()`: the driver rounds the value to the column on write, and `now()` has nanoseconds on Linux JDKs and microseconds on macOS, so the test is green on a developer Mac and red on Linux CI. Create the value at the column precision, for example `OffsetDateTime.now().truncatedTo(ChronoUnit.MICROS)` for a PostgreSQL `timestamp`.
- Checking row-level rules only through a permission API such as `SecureOperations`, or proving that a role can open a view only by navigating in a `@UiTest`. See **Security tests**.
- `spring.main.allow-bean-definition-overriding=true` to replace a bean for one test. Use a distinct `@Primary` bean.
- Authenticating before calling a scheduler/`@Async` entry point and then claiming that path is covered (`references/outside-user-session.md`).
- UI tests that assert only that navigation did not throw. Assert that `UiTestUtils.getCurrentView()` is the target view.
- Opening several views in one UI test: a new-entity detail view changed after opening postpones the next navigation, so the later views are skipped without a failure. Use one test or parameterized case per view.
- Leaving `@UiTest` as the system user when the behavior depends on resolving the current user from the database: the system user has no row there (`references/ui-test.md`).
- Finding UI components by localized text, or comparing a caption with `messages.getMessage(key)` without resolving it in the component's locale or setting the UI locale in the test (`references/ui-test.md`).
- A nested `@TestConfiguration` left out of `@SpringBootTest(classes = {...})`: its beans are silently never defined.
- Looking for dialogs or notifications by walking `UI.getCurrent().getChildren()` instead of the `UiTestUtils` helpers (`references/ui-test.md`).
- `UiTestUtils.getComponent(view, id)` for a component inside a fragment or a `dropdownButton` item (`references/ui-test.md`).
- Calling `click()` on a component in a non-selected `tabSheet` tab: it does nothing. Select the tab first (`references/ui-test.md`).
- Asserting `isVisible()` on a grid column hidden by security (`references/ui-test-hidden-by-security.md`).

## Special cases

### When the test removes a soft-deletable entity

An entity with `@DeletedDate`/`@DeletedBy` is not removed by `dataManager.remove`: the row is only marked, stays in the store for every later run, and is visible to any query with soft deletion off. Teardown that must leave the store clean removes it hard:

```java
dataManager.save(new SaveContext()
        .setHint(PersistenceHints.SOFT_DELETION, false)
        .removing(entity)
        .setDiscardSaved(true));
```

### When the tests are written in Kotlin

- Give each `@Test` function a block body or an explicit `: Unit` return type. An expression body that ends in `assertThrows` returns the exception, and JUnit does not run a test method that returns a value: it only logs a warning, so the build stays green.
- Call `DialogWindows.lookup`, `detail` and `read` with explicit type arguments, for example `dialogWindows.lookup<Customer, CustomerListView>(view, Customer::class.java)`. The view type appears only in their return type, so Kotlin cannot infer it.
- `UiTestUtils.getLastOpenedDialog()` and `getLastOpenedViewDialog()` return `null` when nothing is open: wrap the call in `requireNotNull(...)`.
