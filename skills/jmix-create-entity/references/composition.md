# Parent and child in a `@Composition`

Part of `jmix-create-entity`. Read this when the entity is a parent or child in a `@Composition`.

```java
// parent
@Composition
@OnDelete(DeletePolicy.CASCADE)
@OneToMany(mappedBy = "parent")
private List<ChildLine> lines;  // leave uninitialized

// child
@NotNull
@JoinColumn(name = "PARENT_ID", nullable = false)
@ManyToOne(fetch = FetchType.LAZY, optional = false)
private Parent parent;
```

- The child's back reference is required (all three annotations).
- The parent detail view edits the children through a property-bound
  `<collection property=...>`, and the parent fetch plan includes the collection.
- When the UI opens a child in a dialog, the child needs its own detail view and a view
  policy for it in every role that edits the parent.
