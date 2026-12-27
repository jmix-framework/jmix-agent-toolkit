# Area 2 — main view: from the 2.x structure to Jmix 3

Part of `jmix-migrate-2x-project`. Read this after area 1 (`references/theme.md`), when
`main-view.xml` still has the structure it was scaffolded with under Jmix 2.x. The reference
project and the verification pass are defined in the skill's `SKILL.md`.

The Aura theme CSS ships rules for classes a 2.x descriptor never sets. Every one of those
rules is dead until the descriptor sets the class. Nothing warns you: the app boots, the theme
checks pass, and the main view just looks emptier than the reference project's.

## Step 0 — identify the layout, then what is still 2.x

Which main view the project has decides which reference project to use and which class names
the CSS expects:

```bash
grep -n "<listMenu\|<horizontalMenu\|<mainTabSheet\|<appLayout\|<initialLayout" \
     src/main/resources/**/view/main/main-view.xml
grep -n "class MainView\|extends" src/main/java/**/view/main/MainView.java
```

- `<listMenu>` in a drawer: the side-menu layout. The snippets in this file show it.
- `<horizontalMenu>`: the top-menu layout. Its CSS is `view/main-view-top-menu.css` and selects
  on `jmix-main-view-top-menu-*` classes instead of the ones below.
- `<mainTabSheet>`: Tabbed Application Mode. The reference project needs the add-on too.

For the top-menu and tabbed layouts, take every class name and element from the reference
project's `main-view.xml`, `MainView.java` and view CSS; the snippets below are not theirs.

Then see what is still 2.x:

```bash
grep -n "userIndicator\|logoutButton\|<footer\|<initialLayout\|userMenu" \
     src/main/resources/**/view/main/main-view.xml
grep -oE 'jmix-main-view-[a-z-]+|jmix-initial-layout[a-z-]*' \
     src/main/resources/**/view/main/main-view.xml | sort -u
```

A 2.x side-menu descriptor has a bare `<appLayout>`, `userIndicator` and `logoutButton` inside
the drawer `<footer>`, no `userMenu`, and no `jmix-initial-layout*` class. In the reference
project's `view/main-view.css` you will find rules for:

```
.jmix-main-view-app-layout     .jmix-main-view-header       .jmix-main-view-user-menu
.user-menu-button-content      .user-menu-header-content    .user-menu-avatar
.user-menu-text                .user-menu-subtext
.jmix-initial-layout           .jmix-initial-layout-content
.jmix-initial-layout-title     .jmix-initial-layout-logo
```

Diff the reference project's `main-view.xml` and `MainView.java` against the project's and
port the differences, step by step below. Keep what the project added on purpose (its own menu
items, header components, a custom initial layout); port only the structure and the class
names the CSS needs.

## Step 1 — the app-layout class

The generated `main-view.css` styles the header only through the app-layout class:

```css
vaadin-app-layout.jmix-main-view-app-layout:not([primary-section='navbar']) .jmix-main-view-header { … }
```

Without the class, every header rule silently does nothing (no surface, border, radius or
padding), and the drawer toggle floats on the page background:

```xml
<appLayout classNames="jmix-main-view-app-layout">
```

This step is needed even in a theme-only migration.

`<listMenu themeNames="toggle-reverse"/>` moves the menu toggles to the trailing edge. It is
only cosmetic; use it only if you want that look.

## Step 2 — move user identity into a header user menu

In the header, after `viewTitle`:

```xml
<userMenu id="userMenu"
          themeNames="tertiary" classNames="jmix-main-view-user-menu">
    <items>
        <separator/>
        <actionItem id="substituteUserMenuItem" themeNames="non-checkable">
            <action id="substituteUserAction" type="sec_userMenuSubstituteUser"/>
        </actionItem>
        <separator/>
        <actionItem id="logoutMenuItem" ref="logoutAction" themeNames="non-checkable"/>
    </items>
</userMenu>
```

**Then delete the drawer `<footer>`** holding `userIndicator` and the logout button. Keeping
both compiles and renders, and leaves the user with two logout controls in two places.

Give `logoutAction` a caption, or the menu item renders blank:

```xml
<action id="logoutAction" text="msg:///actions.logout.text" type="logout"/>
```

## Step 3 — install the renderers in the controller

`userMenu` renders nothing useful without them: you get a bare button, not an avatar and name.
Port `userMenuButtonRenderer` and `userMenuHeaderRenderer` from the reference project's
`MainView`, keeping the class names exactly (`user-menu-button-content`,
`user-menu-header-content`, `user-menu-avatar`, `user-menu-text`, `user-menu-text-subtext`,
`user-menu-subtext`): they are what the theme CSS keys off.

```java
@Install(to = "userMenu", subject = "buttonRenderer")
private Component userMenuButtonRenderer(final UserDetails userDetails) { … }

@Install(to = "userMenu", subject = "headerRenderer")
private Component userMenuHeaderRenderer(final UserDetails userDetails) { … }
```

Both start `if (!(userDetails instanceof User user)) return null;`, so a project whose user
class is not the entity silently renders nothing. The name helper reads `firstName` /
`lastName` and falls back to `username`; check that the project's `User` has those attributes
before copying it.

## Step 4 — the initial layout

The initial layout is what the main view shows when no view is open. A 2.x project usually
left it empty, and a fresh Jmix 3 project fills it like this:

```xml
<initialLayout id="initialLayout" classNames="jmix-initial-layout">
    <div classNames="jmix-initial-layout-content">
        <h1 text="msg://applicationTitle.text" classNames="jmix-initial-layout-title"/>
        <image resource="public/images/logo.png" classNames="jmix-initial-layout-logo"/>
    </div>
</initialLayout>
```

- **Empty in the project:** port the reference project's content.
- **The project has its own content** (a dashboard, a welcome text): keep it. The
  `jmix-initial-layout*` classes only matter for elements that should look like the
  reference's; add them where they fit, or leave the content as it is.

A logo under `public/` loads only with the filter chain from area 3 (`references/security.md`).
The file belongs at `src/main/resources/META-INF/resources/public/images/`.

The initial layout renders **only when no view is open**, so it is invisible on any deep link;
navigate to `/` to see it.

## Step 5 — the message keys

Follow `jmix-add-i18n-keys` for where and how to add them. The keys this area uses:

- `applicationTitle.text`: already present from the 2.x project; the initial-layout title
  reuses it.
- `actions.logout.text`: a framework key, referenced as `msg:///…`.
- `userMenu.substituted`: **the reference renderer uses this key, and the scaffold does not
  define it.** Add it unprefixed (no `<package>/` group): the renderer calls
  `messages.getMessage(String)`, a plain global lookup.

`Messages.getMessage` returns the key itself when the message is missing, so a missing key
renders as the literal text `userMenu.substituted`. It surfaces only while a user is
substituted, which is exactly when nobody is looking.

## Anonymous checks

None: the main view needs an authenticated session. Area 3 checks the logo URL logged out.

## Logged-in checks

```js
// The header rules apply: real values, not ['0px', '0px'] (side-menu layout)
const h = getComputedStyle(document.querySelector('.jmix-main-view-header'));
[h.borderBottomWidth, h.borderStartStartRadius]
document.querySelector('vaadin-app-layout').classList.contains('jmix-main-view-app-layout')

// The user-menu classes resolve to real theme rules
getComputedStyle(document.querySelector('.user-menu-button-content')).display  // 'grid'
!!document.querySelector('.user-menu-avatar')                                  // true

// At /, with no view open: the logo decoded instead of a broken-image box
document.querySelector('.jmix-initial-layout-logo').naturalWidth   // not 0

// No key leaked into the UI as literal text
document.body.innerText.match(/msg:\/\/|userMenu\.substituted/)    // null
```

Then open the user menu and confirm the avatar header and the **Log out** item.

**`substituteUserMenuItem` is hidden when the user has no substitution candidates. That is
correct behaviour, not a failed port**; do not "fix" it.

## Forbidden

- Copying the side-menu snippets into a top-menu or tabbed-mode main view instead of taking
  them from a reference project with the same layout.
- Replacing the project's own initial layout, menu items or header components with the
  reference's instead of porting only the structure and classes.
- Leaving a bare `<appLayout>` without `classNames="jmix-main-view-app-layout"`.
- Adding `userMenu` and keeping the drawer `<footer>` with `userIndicator` and the logout
  button: two logout controls.
- Copying the renderers while renaming any `user-menu-*` class, or setting the classes without
  installing the renderers.
- Calling `messages.getMessage("userMenu.substituted")` without defining the key, or defining
  it under a `<package>/` group.
- Judging the initial layout from a deep link; it renders only at `/`.
- Treating a hidden `substituteUserMenuItem` as a failed port.
