# Area 3 — public assets: the `/public/**` filter chain

Part of `jmix-migrate-2x-project`. Read this when a view loads a file from
`META-INF/resources/public/`, such as the initial-layout logo from area 2
(`references/main-view.md`). The reference project and the verification pass are defined in
the skill's `SKILL.md`.

## The symptom

The file is in place and served, and Spring Security still denies it: the browser shows a
broken-image box, `curl` gets a 403, and the server logs nothing above DEBUG. It looks like a
missing file and is not.

## Why

The scaffolded `<App>SecurityConfiguration` is an **empty class**: the filter chain for
`/public/**` exists only as an example inside its javadoc. Every new Jmix project ships it that
way, so this is not damage from the upgrade, and the reference project has the same gap.

## The step — add the public filter chain

In the project's `<App>SecurityConfiguration`:

```java
@Bean
@Order(JmixSecurityFilterChainOrder.CUSTOM)
SecurityFilterChain publicFilterChain(HttpSecurity http) throws Exception {
    http.securityMatcher("/public/**")
            .authorizeHttpRequests(authorize -> authorize.anyRequest().permitAll());
    return http.build();
}
```

This is a security decision, not boilerplate: it serves everything under
`META-INF/resources/public/` to **anonymous** callers. The logo needs that, because the login
view shows it before anyone authenticates. So keep that directory to public branding assets
and nothing else. If the project already has security configuration, add only this chain and
leave its other chains and their order alone.

## Anonymous checks

```bash
# Logged OUT, no session: must be 200 with an image content type, not 403
curl -s -o /dev/null -w "%{http_code} %{content_type}\n" \
     http://localhost:8080/public/images/logo.png
```

Use the project's port and the path of an asset it actually serves.

## Logged-in checks

None of its own; the logo check in area 2 confirms the image decodes in the main view.

## Forbidden

- Shipping `<image resource="public/…">` without the `/public/**` filter chain, or concluding
  from the broken image that the file is missing; it is served, and denied.
- Widening the chain past `/public/**`, or putting anything but public branding assets under
  `META-INF/resources/public/`.
- Changing the project's other security chains while adding this one.
