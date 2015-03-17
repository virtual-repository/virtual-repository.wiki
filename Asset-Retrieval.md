After it has [discovered](Asset Discovery) all the relevant codelists, our [`Listman`](Application API) application can build some UI that allows users to browse the codelists and select one for import. 

When one codelist is selected, `Listman` can look it up with the `virtual-repository`:

```java
String id = ...retrieve identifier from user selection...
...
Asset selected = repo.lookup(id);
```

Asset in hand, `Listman` can ask the `virtual-repository` to retrieve its content in some [content API](Domain Concept). Which API should that be? Ideally whatever API `Listman` wants to work with, provided that it "makes sense" for codelists and that it is supported by the `virtual-repository`.

Here's a key concept now. Out of the box, the `virtual-repository` does not support any content API. Content APIs are typically _defined_ by extensions, and must be supported by the plugin that discovered the asset and that will be asked to retrieve its content from that same repository. 

In our case, let us imagine that our [`virtual-tabular`](Initialisation) extension defines a `Table` API for codelists, and that both our [`virtual-acme`](Initialisation) and [`virtual-registry`](Initialisation) plugins support it. Then content retrieval can be as simple as follows:

```java
Table table = repo.retrieve(selected).as(Table.class).blocking();
```

Sadly, it is not always the case that all installed plugins support the same content API. For example, if our [`virtual-registry`](Initialisation) plugin supports only a `CodelistBean` API from some famous third-party library, retrieval becomes a bit more convoluted:

```java
if (repo.canRetrieve(selected).as(Table.class) {
....repo.retrieve(selected).as(Table.class)...;
}
else if (repo.canRetrieve(selected).as(CodelistBean.class) {
....repo.retrieve(selected).as(CodelistBean.class)...;
}
else
 throw new RuntimeException("cannot retrieve codelist with one with supported API!");

```

Then it's up to `Listman` to reconcile the two APIs with its codelist import requirements.