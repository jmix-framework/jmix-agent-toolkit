---
name: jmix-verify-api-symbol
description: Use before typing a class, method, enum constant, event inner class, or icon name that you have not seen in this project. Checks that it exists in the project's Jmix version.
---

# Verify API symbols before you type them

API names typed from memory often do not exist. They look right, then break
`compileJava` or, worse, fail only when the view opens. Check every symbol you
have not already seen in this project's source tree before you type it.

## When to run

Before typing any of:

- A `VaadinIcon` constant, in Java or in an XML `icon="..."` attribute
- An `@Install` / `@Supply` subject or a `@Subscribe` event type: a wrong one
  compiles and fails only when the view opens or the event fires
- A class whose package you are guessing, an event inner class, or a builder
  method (`.editEntity()` or `.withEntity()`?)
- A Jmix action type id, a security-role enum constant, or an XML attribute you
  have not used yet

If the exact symbol is already used in this project's `src/` (descriptors
included), copy that call site; it needs no lookup.

## How to verify

Go down this list and stop at the first check that confirms the symbol. Use a
later check only when the earlier ones are not available or do not confirm it.
A tool listed by name only is available: load it with your tool search.

1. **Docs MCP, the first check when connected.** Query the official Jmix docs
   for the exact symbol or call shape. Use the first of these two servers that
   works:

   - **Context7.** Query it with the Jmix library id
     `/jmix-framework/jmix-context7`.
   - **Jmix docs MCP.** Use it when no Context7 tool is available (their names
     contain `context7`), or when a Context7 call fails because the API key is
     missing or rejected. It is usually registered as `jmix-docs`; find it by
     its tool `search-jmix-docs`. Pass the symbol or the call shape as
     `queryText`, `jmixVersion: "v2"`, and `maxResults: 5` (without a limit the
     response can be tens of kilobytes). It needs no API key.

   Neither server is filtered to the version the project pins. If the docs
   disagree with the jars of the version the project resolves (check 3), the
   jars win. For an XML attribute, or a member that may be newer than the
   pinned version, confirm it in the resolved jars even when the docs show it.
   A docs example confirms only the symbol and its package, not that its
   annotations or pattern are complete; for those, follow the skill of the
   artifact you write (for example `jmix-create-entity`).

2. **IDE symbol search, if available.** Read the fully-qualified name and
   members to settle package guesses and whether a constant or inner type
   exists.

3. **`javap` on the dependency jars, the fallback that always works.** It
   prints the real members and signatures, and it is the only check for a
   symbol with no call site anywhere.

   ```bash
   V=2.8.1   # the Jmix version the project pins
   # the Jmix version the project pins; if empty, read it from gradle.properties
   # or the version catalog
   V=$(sed -nE "s/.*bomVersion *= *['\"]([^'\"]+)['\"].*/\1/p" build.gradle*)
   CP=$(find ~/.gradle/caches -name "jmix-*-$V.jar" | tr '\n' ':')
   "$JAVA_HOME/bin/javap" -p -cp "$CP" io.jmix.flowui.Dialogs
   ```

   This puts all Jmix jars of the pinned version on one classpath (`-p` also
   lists non-public members). `VaadinIcon` names are mirrored in
   `io.jmix.flowui.kit.icon.JmixFontIcon`, so this classpath covers icons. For
   another Vaadin or library class, use that library's jar of the resolved
   version. An `@Install` subject `x` is valid when the target class has a
   `setX` or `addX` method.
   `javap` ships inside the JDK and is often NOT on `PATH` — call it as
   `$JAVA_HOME/bin/javap`.

   `javap` shows that a symbol exists, not that a Kotlin call to it compiles.
   If the project is written in Kotlin, first read `references/kotlin.md` in
   this skill's folder.

   **Read the version the project resolves, not the newest one cached.**
   Whenever you read a framework artifact (a jar, an XSD, a sources archive),
   resolve the pinned version first (`gradle.properties`, the BOM, or
   `./gradlew dependencies`) and read only that artifact. The cache often holds
   several versions of a module, and the newest is often an unreleased
   `*.999-SNAPSHOT` whose API and XSD are supersets of the released one. This
   matters most for **XML descriptor attributes**: an attribute that exists
   only in the snapshot XSD compiles fine and shows up as an IDE inspection
   error or a render-time failure, never at `compileJava`.

4. **Last resort:** copy the exact shape of a real call site from another
   codebase or a reference app. A grep hit proves the
   symbol exists; a grep miss proves nothing. Use check 3 whenever the
   question is "which overloads exist", even when the class is already called
   elsewhere in the project.

If nothing confirms a symbol, do not type it. Pick one you can confirm, or
omit the optional decoration (e.g. drop an icon attribute rather than guess a
constant).

## Forbidden

- An invented `VaadinIcon` constant (`VaadinIcon.ARROW_UP_DOWN`): the view
  fails to open with `No enum constant`. The enum is small and
  irregular; confirm the name or omit the icon.
- A handler whose subject or parameter type is wrong (an `@Install` subject
  the target has no setter for; a button click handler not typed
  `com.vaadin.flow.component.ClickEvent<JmixButton>`): it compiles, then fails
  when the view opens or at the click. Confirm the setter or event type first.
- `io.jmix.flowui.component.markdown.Markdown`: no such class. The `<markdown>`
  component is Vaadin's `com.vaadin.flow.component.markdown.Markdown`; Jmix's
  own is the different `markdownEditor`.
- A jar, XSD, or sources archive of another version than the project resolves
  (often a cached `*.999-SNAPSHOT`): an attribute from it compiles and fails
  only in the IDE inspection or at render time. Resolve the version first.
