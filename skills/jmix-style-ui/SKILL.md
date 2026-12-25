---
name: jmix-style-ui
description: Use before styling Jmix Flow UI components with getStyle().set(...), class names, theme variants, or CSS custom properties (--aura-*, --lumo-*, --vaadin-*) in views, fragments, or renderers.
---

# Style Flow UI components

Applies to any component you style: view and fragment layouts, grid renderers,
badges, cards, and components built in a controller.

## Step 0 — identify the active theme before typing a token

Each theme defines its own tokens (CSS custom properties). A token the active
theme does not define fails silently: no error, every gate green, the browser
falls back (color → inherited, background → transparent, radius → `0`).

```bash
# the main application class declares the theme stylesheets
grep -rn "@StyleSheet\|@Theme" src/main/java --include='*.java'
```

- `@StyleSheet(Aura.STYLESHEET)` + `@StyleSheet(JmixAura.STYLESHEET)` → **Aura**,
  tokens are `--aura-*` (Jmix 3's newer default).
- A Lumo theme declaration (or neither of the above) → **Lumo**, tokens are
  `--lumo-*`.

Your own rules go in the project stylesheet that the application declares
(e.g. `themes/<app>-aura/styles.css` under `src/main/resources/META-INF/resources/`)
or a file it imports — not in the folder of the other theme.

## Where the styling belongs — in this order

**1. A CSS rule in the project theme + `classNames` — preferred.** It keeps
values out of Java and in one place:

```css
/* src/main/resources/META-INF/resources/themes/<app>-aura/view/<view>.css */
.order-card {
    border: 1px solid var(--vaadin-border-color-secondary);
    border-radius: var(--vaadin-radius-m);
}
```

```xml
<vbox id="orderBox" classNames="order-card"/>
```

A new CSS file is not loaded on its own: add `@import url('view/<view>.css');`
to the theme's `styles.css`. Otherwise its rules never apply, with no error.

**2. A built-in component theme variant — for looks the component already has.**
Do not re-implement a badge, a colored button, or a size with hand-written CSS.
A badge is the `<badge>` component (`Badge` + `BadgeVariant.SUCCESS` …) in
Jmix 3.1+; in Jmix 3.0, a span with `themeNames="badge success"`.

A variant name is theme-specific, like a token: a `*Variant` constant is only a
string the theme has to style. `ButtonVariant.LUMO_TERTIARY_INLINE`
(`tertiary-inline`) does nothing under Aura; `AURA_DANGER` (`danger`) does
nothing under Lumo. Prefer the theme-neutral constants (`PRIMARY`, `TERTIARY`,
`SUCCESS`, `WARNING`, `ERROR`, `SMALL`, `LARGE`), and before using any other
name, read `references/theme-variant.md` in this skill's folder.

**3. Inline `getStyle().set(...)` — last resort**, only for a one-off value
computed at runtime (a color from data, a measured width), never for a look
that repeats across components or grid rows.

## Tokens that exist — enumerate them, do not invent them

A token must appear in the active theme's stylesheet, or in Vaadin's base layer
below. Do not guess:

```bash
# after a build, the theme is in node_modules
grep -rhoE '\-\-aura-[a-z0-9-]+' node_modules/@vaadin/aura/ | sort -u
grep -rhoE '\-\-lumo-[a-z0-9-]+' node_modules/@vaadin/vaadin-lumo-styles/ | sort -u

# no node_modules? read it from the resolved jar (Lumo: vaadin-lumo-theme-*.jar, lumo/lumo.css)
JAR=$(find ~/.gradle/caches -name 'vaadin-aura-theme-*.jar' | grep -v sources | tail -1)
unzip -p "$JAR" 'META-INF/resources/aura/aura.css' | grep -ohE '\-\-(aura|vaadin)-[a-z0-9-]+' | sort -u
```

Aura tokens you reach for most:

| Purpose | Aura token |
|---|---|
| accent / link text | `--aura-accent-text-color` |
| accent fill | `--aura-accent-color` |
| text ON an accent fill | `--aura-accent-contrast-color` |
| border | `--aura-accent-border-color` |
| panel / card background | `--aura-surface-color`, `--aura-surface-color-solid` |
| page background | `--aura-background-color`, `--aura-app-background` |
| corner radius | `--vaadin-radius-s` / `-m` / `-l`. `--aura-base-radius` is a unitless multiplier (`3`), not a length: `border-radius: var(--aura-base-radius)` computes to `0` |
| font size | `--aura-font-size-xs` … `-xl` |
| font weight | `--aura-font-weight-regular` / `-medium` / `-semibold` |
| shadow | `--aura-shadow-xs` / `-s` / `-m` |
| status colors | `--aura-red`, `--aura-green`, `--aura-yellow`, `--aura-orange`, `--aura-blue`, `--aura-purple` (each with a `-text` variant, e.g. `--aura-red-text`), `--aura-neutral` (no `-text` variant) |

**Vaadin's base styles define a theme-neutral core under every theme**, and the
theme retunes it. Use it for common needs — Aura has no secondary-text token of
its own:

| Purpose | `--vaadin-*` token (any theme) |
|---|---|
| body / muted / disabled text | `--vaadin-text-color`, `--vaadin-text-color-secondary`, `--vaadin-text-color-disabled` |
| plain border | `--vaadin-border-color`, `--vaadin-border-color-secondary` |
| background | `--vaadin-background-color`, `--vaadin-background-container`, `--vaadin-background-container-strong` |
| radius, gap, padding | `--vaadin-radius-s/m/l`, `--vaadin-gap-xs…xl`, `--vaadin-padding-xs…xl` (Lumo does not retune these: there, `--lumo-border-radius-m` and `--lumo-space-*` match its controls) |
| focus ring | `--vaadin-focus-ring-color`, `--vaadin-focus-ring-width` |

Other `--vaadin-*` names (e.g. `--vaadin-card-background`) exist only where a
theme defines them: verify them in the active theme's stylesheet.

The two themes are not name-for-name equivalents: never turn a Lumo name into
an `--aura-` one. Aura has no `--lumo-secondary-text-color` /
`--lumo-contrast-*pct` counterparts; use the `--vaadin-*` core above.

No suitable token in the active theme: use a `--vaadin-*` core token, define your
own custom property in the project stylesheet, or a literal neutral value
(`rgba(128, 128, 128, 0.3)`) — never a token of the other theme.

When a token carries something essential (a link's affordance, a status color),
add a theme-independent cue too, e.g. `text-decoration: underline` next to the
accent color.

If a component paints to a `<canvas>` or passes color options directly to a
JavaScript drawing API (some charts and diagrams), first read `references/drawing-api-colors.md` in this skill's folder.

## Verify — the computed style, in a browser

Reading the Java or the CSS proves nothing, and compile and `test` never render.
With a browser tool (Gate 3 in `jmix-verify-bootrun`), read the computed value:

```js
getComputedStyle(document.querySelector('#statusLabel')).color
```

A resolved token gives a real value (`rgb(...)`); an undefined one gives the
inherited or initial value. Do the same for `borderRadius`/`borderColor`, and
compare a component with a variant against a plain one of the same type: if
they match, the variant does nothing. Without a browser tool, report
`styling not browser-verified`.

## Forbidden

- A `--lumo-*` token in an Aura app or `--aura-*` in a Lumo app, or a guessed
  name: undefined, the browser silently falls back. Use a token from the active
  theme's stylesheet or the `--vaadin-*` core.
- `border-radius: var(--aura-base-radius)`: a unitless multiplier, computes to
  `0`. Use `--vaadin-radius-*`.
- A theme variant the active theme does not style (`tertiary-inline` under
  Aura, `danger` under Lumo): compiles and does nothing. Check it in
  `references/theme-variant.md`.
- A new CSS file that no stylesheet `@import`s: its rules never apply.
- `ThemeList.add("badge pill")`: Jmix 3.0 stores one entry that `remove`/`contains`
  miss; 3.1 splits it with a warning and `addAll` throws. One name per entry.
- `var(...)` in an option a JavaScript drawing API consumes, unless the
  component resolves CSS custom properties: the drawing API does not.
- "Styling works" from a green compile or `test`: neither renders anything.
