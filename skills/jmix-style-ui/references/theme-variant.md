# Theme variants

Part of `jmix-style-ui`. Read this when you add a theme variant.

Grep every stylesheet the app declares, not just the Vaadin one. A Jmix app
loads `Aura.STYLESHEET` and `JmixAura.STYLESHEET`, each with its own
`[theme~=...]` rules, so a name missing from one may be styled by the other
(the span badge's `badge` and `pill` come from the Jmix layer).

```bash
# the cache usually holds several versions — list them and set the two variables
# to the ones matching the project's Vaadin and Jmix versions
find ~/.gradle/caches \( -name 'vaadin-aura-theme-*.jar' \
  -o -name 'jmix-flowui-themes-*.jar' \) ! -name '*-sources.jar'
JAR=...     # vaadin-aura-theme-<vaadin version>.jar
JMIX=...    # jmix-flowui-themes-<jmix version>.jar

# 1. the Vaadin layer (Aura.STYLESHEET) — one file, values unquoted
unzip -p "$JAR" 'META-INF/resources/aura/aura.css' \
  | grep -ohE "theme~=['\"]?[a-z0-9-]+" | sed -E "s/theme~=['\"]?//" | sort -u

# 2. the Jmix layer (JmixAura.STYLESHEET) — ~120 files, values quoted.
# Extract, then grep: on Windows unzip a '*' does not cross '/', so a member
# glob prints nothing. The whole jar is under 1 MB.
DIR=$(mktemp -d)
unzip -oq "$JMIX" -d "$DIR"
grep -rhoE "theme~=['\"]?[a-z0-9-]+" "$DIR/META-INF/resources/themes/jmix-aura" \
  | sed -E "s/theme~=['\"]?//" | sort -u
```

Under Lumo the same two commands read `META-INF/resources/lumo/lumo.css` in
`vaadin-lumo-theme-*.jar` and the extracted `themes/jmix-lumo` folder (Jmix 2.x
ships `jmix-lumo` only). A name can also be styled in the project's own theme
CSS — grep that folder too.

Known differences (Aura 25.1–25.3, Jmix 3.0/3.1): `primary`, `tertiary`,
`success`, `warning`, `error`, `small`, `large` work on buttons in both themes;
`tertiary-inline`, `contrast` and `icon` are Lumo-only; `danger` is Aura-only.

Read the selector, not just the name: a hit does not mean the variant works on
your component. In the Jmix layer `contrast` exists only as
`[theme~='badge'][theme~='contrast']` and `icon` only on one specific menu bar,
so on a plain button both still do nothing.
