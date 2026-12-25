---
name: jmix-add-i18n-keys
description: Add complete Jmix message keys for entities, enums, views, actions, and validation text, and configure official Jmix framework translations for non-English applications.
---

# Add I18n Keys

Use this skill whenever adding user-visible text, entities, enum values, views,
validation messages, or a non-English application locale.

## Steps

1. Find every locale file of the application bundle (`messages_<locale>.properties` in the
   base package) and add each new key to all of them.
2. Entity, attribute and enum keys follow the data-model convention, one key per enum
   constant. View titles, button text, labels and dialog text are view-local keys. Follow
   the key style of the project's existing views (`UserListView.title` in a generated
   project); the reference and its key must match in case.
3. Use `msg://` in XML, `MessageBundle` in view controllers, `Messages` in services and
   beans. `formatMessage` uses `String.format`: placeholders are `%s`.
4. A non-English locale: add the official translations, see **Non-English locale**. A new
   locale: add it to `jmix.core.available-locales`, see **When the task adds a locale**.
   Text built outside a UI request, or a record renamed in titles or the menu: see the
   sections below.
5. Before finishing, run both passes of the **Exact reference audit**.

## Keys and references

Every key carries its group, the package before `/`:

```properties
com.company.app.entity/Customer=Customer
com.company.app.entity/Customer.name=Name
com.company.app.entity/OrderStatus.NEW=New
com.company.app.view.customer/CustomerListView.title=Customers
com.company.app.view.customer/createOrderButton.text=Create order
```

A brief `msg://<key>` resolves against the view's group: the package of its controller, or
the descriptor's `messagesGroup`. Use it only for keys of that group. Entity captions, menu
titles, shared keys and keys of another view need the full `msg://<group>/<key>`:

```xml
<item view="Customer.list" title="msg://com.company.app.view.customer/CustomerListView.title"/>
<h4 text="msg://com.company.app.entity/Customer.orders"/>
```

Bean Validation messages put the full reference in braces:
`@NotNull(message = "{msg://com.company.app.entity/Customer.email.required}")`.

## Exact reference audit

### 1. Verify references

Check that every message reference in changed XML and Java exists, with identical case,
in every locale file, under the group the reference resolves to.

### 2. Verify translated values

Review every locale bundle other than the one the keys are written in for values left
from the template, an `en,<other>` application included: its second bundle is generated
as an English template, every key in it resolves, and pass 1 does not find them. Read
each such file completely, seed keys of the login view, main view, menu and user entity
included, not only the lines you changed. For a non-Latin locale this lists likely
leftovers (review each match; names and abbreviations can be valid):

```bash
rg -n '^[^#=]+=[\x00-\x7F]+$' -g 'messages_<locale>.properties' src/main/resources
```

When the task adds keys to a bundle that is still an untouched template, translate the
whole bundle, or translate only the new keys and say in your report which keys are left.

## Non-English locale

Application bundles translate only application text. For each supported non-English
locale add `implementation 'io.jmix.translations:jmix-translations-<locale>'` to
`build.gradle`, without a version (the BOM resolves it). The codes are listed in the
jmix-docs page "Framework Translations"; `pt-br`, `zh-cn`, `zh-tw` carry a region. Add it
before writing any file under `io/jmix/...`; override only messages the module lacks or
that you reword. English `True`/`False` captions show the translation is not active.

## When the task adds a locale

The login view offers the locales in `jmix.core.available-locales`. Set the full list
(`jmix.core.available-locales=en,es`) in the application's `application.properties`; an
add-on's `module.properties` has the lowest precedence and cannot add a locale.

## When text is built outside a UI request

`Messages` methods without a `Locale` use the current authentication's locale: under
`SystemAuthenticator` the first of `jmix.core.available-locales`, and with no
authentication they throw `IllegalStateException: Authentication is not set`. When the
recipient's language is known (REST, scheduled or background code), pass its `Locale` to
every call, for example `messages.formatMessage(group, key, locale, params)`.

## When the task renames a record

The entity caption (`com.company.app.entity/Order=`) is also shown outside your views: in
the save notification (`info.EntitySaved`), the entity inspector, the entity log and the
role screens. Rename it in every locale file in the same change as the titles and menu.

## Forbidden

A missing key never fails a build or a view: the UI shows the raw key.

- Hardcoded user-visible text in XML or Java controllers: it is never translated.
- A key added to one locale file only: the raw key in the other locales.
- A brief `msg://key` to a key of another group, or a key whose case differs from the
  reference: the raw key.
- `{0}` or `${0}` in a message passed to `formatMessage`: printed literally. Use `%s`.
- Translating the new keys of an untouched template bundle and silently leaving its seed
  keys: a half-translated UI.
- Copies of framework or add-on bundles instead of the `jmix-translations-<locale>`
  module: they go stale after a Jmix upgrade.
