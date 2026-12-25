---
name: jmix-create-fragment
description: Create or change reusable Jmix Flow UI fragments, embedded fragment instances, provided data components, fragment facets, host event subscriptions, or fragment renderers.
---

# Create Fragment

Use this skill when UI should be reusable inside one or more views or fragments; keep one-off layout inside the view.

## Steps

1. Create the controller in the relevant `view/...` package. It extends `Fragment<RootComponentType>` and has `@FragmentDescriptor("fragment-file.xml")`.
2. Create the descriptor with the fragment namespace and a required `<content>` holding one root component of the controller's generic type (`<vbox>` = `VerticalLayout`, `<hbox>` = `HorizontalLayout`, `<formLayout>` = `FormLayout`).
3. Add `<data>` only for data the fragment owns. For the host view's entity or containers, read **Host data** below.
4. Decide where the fragment loads its data with **Lifecycle** below. For automatic loading, saved settings, URL query parameters, or a timer, read **Facets** below.
5. Pass parameters through public setters: XML `<properties>` on a declared fragment, a direct call on one created in code.
6. Add message keys for user-visible labels, captions, and action text.
7. Inside the fragment, inject its components with `@ViewComponent` or use `getInnerComponent(id)`. From the host, call the fragment's public methods: its inner components have fragment-scoped ids, so the host cannot find them by id.
8. For a grid column or `virtualList` item, use a fragment renderer: a controller extending `FragmentRenderer<Root, Entity>` with `@RendererItemContainer("itemDc")`, declared with `<fragmentRenderer class="..."/>`. Keep it read-only.
9. The views that embed the fragment count as changed for the `jmix` gates: fragment wiring errors appear only when the host view opens.

## Lifecycle

The fragment's `ReadyEvent` fires before host code can pass it anything: for a fragment declared in the host XML, before the host's `InitEvent`; for `fragments.create(...)`, inside that call. Only XML `<properties>` are applied by then.

- A loader without parameters: `getFragmentData().loadAll()` in `ReadyEvent`, or `fragmentDataLoadCoordinator` (see **Facets**).
- A loader that needs a value from the host (the edited entity, the selected row): set the parameter and call `load()` in the setter, and have the host call the setter whenever the value changes.
- `@Subscribe(target = Target.HOST_CONTROLLER)` receives a host `InitEvent`, `BeforeShowEvent` or `ReadyEvent` only if the fragment exists before that event fires.

## Controller Template

```java
import com.vaadin.flow.component.orderedlayout.VerticalLayout;
import io.jmix.flowui.fragment.Fragment;
import io.jmix.flowui.fragment.FragmentDescriptor;
import io.jmix.flowui.view.Subscribe;

@FragmentDescriptor("customer-summary-fragment.xml")
public class CustomerSummaryFragment extends Fragment<VerticalLayout> {
    @Subscribe
    public void onReady(final ReadyEvent event) {
        getFragmentData().loadAll(); // only loaders without host-supplied parameters
    }
}
```

## XML Skeleton

```xml
<fragment xmlns="http://jmix.io/schema/flowui/fragment">
    <data>
        <collection id="customersDc" class="com.company.app.entity.Customer">
            <fetchPlan extends="_base"/>
            <loader id="customersDl" readOnly="true">
                <query><![CDATA[select e from Customer e]]></query>
            </loader>
        </collection>
    </data>
    <content>
        <vbox id="root">
            <dataGrid id="customersDataGrid" dataContainer="customersDc">
                <columns>
                    <column property="name"/>
                </columns>
            </dataGrid>
        </vbox>
    </content>
</fragment>
```

## Embedding

```xml
<fragment id="customerSummaryFragment"
          class="com.company.app.view.customer.CustomerSummaryFragment"/>
```

```java
CustomerSummaryFragment fragment =
        fragments.create(this, CustomerSummaryFragment.class, "customerSummaryFragment");
targetLayout.add(fragment);
```

## Host data

Mark host-owned containers and loaders `provided="true"` (other attributes are ignored); the host view or enclosing fragment declares a data component with the same id and loads it.

```xml
<instance id="customerDc" class="com.company.app.entity.Customer" provided="true"/>
```

## Facets

A fragment's `<facets>` takes `fragmentDataLoadCoordinator`, `fragmentSettings`, `urlQueryParameters` and `timer`, not the view names.

- `fragmentDataLoadCoordinator auto="true"` loads the fragment's loaders on the host's `BeforeShowEvent`, and those with `:component_`/`:container_` parameters when that value changes. It never loads a loader whose parameter is set from code. Do not also call `loadAll()` for its loaders.
- Saved settings of the fragment's components (grid columns, filters) need `fragmentSettings` in the fragment: the host view's `settings` facet does not reach them.
- `fragmentSettings` and `urlQueryParameters` need an `id` on the embedded fragment instance.

## Forbidden

- `Fragment<X>` whose `X` differs from the `<content>` root: `GuiDevelopmentException` "content type and XML content type don't match" when the host opens. Use the class the root element creates.
- `dataLoadCoordinator` or `settings` in a fragment's `<facets>`: `ClassCastException` (fragment cannot be cast to `View`) when the host opens. Use `fragmentDataLoadCoordinator` / `fragmentSettings`.
- `fragmentSettings` or `urlQueryParameters` in a fragment embedded without an `id`: `IllegalStateException` when the host opens. Set `id` on `<fragment>` or pass it to `fragments.create(this, X.class, "id")`.
- Loading a loader with a host-supplied parameter in the fragment's `ReadyEvent`: `IllegalStateException: Query argument … not found`, the host view does not open. Load it in the setter (**Lifecycle**).
- That loader under `fragmentDataLoadCoordinator auto="true"` only: it never loads, the fragment stays empty. Load it in the setter.
- `provided="true"` without a same-id data component in the host: `IllegalArgumentException: Container '…' not found` when the host opens.
