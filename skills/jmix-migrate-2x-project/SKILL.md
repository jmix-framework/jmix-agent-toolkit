---
name: jmix-migrate-2x-project
description: "Use after Studio's platform upgrade of a Jmix 2.x project to 3.x, to finish what that upgrade leaves on 2.x: the Lumo theme and utility classes (to Aura), the main view structure (user menu, initial layout), and the public filter chain the logo needs. Every gap compiles and passes tests, so each area is checked in a browser."
disable-model-invocation: true
---

# Migrate a project upgraded from Jmix 2.x

Studio's platform upgrade (2.x → 3.x) updates the BOM, the Gradle plugin and wrapper,
dependencies and some configuration, and stops there. The project still renders with Lumo,
and its main view keeps the 2.x structure. Every gap below compiles, passes `test`, and
shows up only in a browser.

## Areas, in order

| # | Area | Read | Needed when |
|---|---|---|---|
| 1 | Theme: Lumo → Aura, Lumo utility classes | `references/theme.md` | the project should use Aura |
| 2 | Main view: app-layout class, user menu, initial layout | `references/main-view.md` | `main-view.xml` still has its 2.x structure |
| 3 | Public assets: the `/public/**` filter chain | `references/security.md` | a view loads a file from `META-INF/resources/public/`, such as the initial-layout logo |

The files are in this skill's folder. Read only the areas you work on, in this order:
area 2 styles its classes with area 1's CSS, and area 3 serves area 2's logo. A theme-only
migration is area 1 plus the `<appLayout>` class from area 2's Step 1, without which every
header rule of the Aura CSS does nothing.

## The reference project — one for all areas

Every area ports from a fresh Jmix 3 project instead of writing from memory. **Ask the user
for it**: the path to one they have, or a throwaway project they create in Studio. Do not
search the filesystem for one. It must match the project being migrated:

- the same Jmix 3 version, created with the **Aura** theme;
- the same main view layout: side menu (`<listMenu>`) or top menu (`<horizontalMenu>`),
  and the Tabbed Application Mode add-on if the project uses it (`<mainTabSheet>`);
- untouched: `<app>.css` is still `/* Define your styles here */`, and `main-view.xml` and
  `MainView.java` are as Studio generated them. Otherwise you inherit someone's project code.

Diff the reference against the project and port the differences. The snippets in the area
files show a fresh project with the side menu; where the reference differs, the reference
wins.

## Rules for every area

- Class names are a contract with the generated theme CSS: copy them from the reference, as
  a typo matches no rule and fails silently.
- Stay in the area you are in. For tokens and CSS classes follow `jmix-style-ui`; for
  message keys follow `jmix-add-i18n-keys`.
- A green compile, IDE inspection or `test` proves nothing here; none of them renders a page.

## Verify — one pass for all the areas you did

1. If area 1 changed anything: before starting the app, run `./gradlew clean vaadinClean`
   and the leftover check from `references/theme.md`, Step 4.
2. Start the app. Logged out, run each area's **Anonymous checks** yourself.
3. Ask the user to log in **once**, then run every area's **Logged-in checks** in one pass.
   An agent must not type passwords into the login form, and every app restart drops the
   session, so collect all failures before you fix and restart.
4. Report per area which checks ran, where, and what they returned.

## Forbidden

- Searching the filesystem for a reference project instead of asking the user.
- A reference project with another theme, another main view layout, or edited files.
- Hand-writing what the reference project provides (theme CSS, descriptor, renderers).
- Doing area 2 or 3 before area 1, or dropping the `<appLayout>` class from a theme-only
  migration.
- Typing passwords into the login form.
- Calling an area done on a compile, a green `test`, or the login view alone.
