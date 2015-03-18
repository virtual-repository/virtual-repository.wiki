After it has [discovered](Asset Discovery) all the relevant codelists, our hypothetical [`Listman`](Application API) application can build some UI that allows users to browse codelists and select them for import. 

When one codelist is selected, `Listman` can look it up with the `virtual-repository`:

```java
String id = ...retrieve identifier from user selection...
...
Asset selected = repo.lookup(id);
```

Asset in hand, `Listman` can go back to the `virtual-repository` and ask to retrieve its content in some [content API](Domain Concept). Which API should that be? Ideally whatever API `Listman` wants to work with, provided that it is supported by the `virtual-repository`.

Here's a key concept now: out of the box, the `virtual-repository` does not support any content API. Content APIs are supported by the plugin that discovered the asset and that will be asked to retrieve its content. 

In our case, let us imagine that both our [`virtual-acme`](Initialisation) and [`virtual-registry`](Initialisation) plugins support the same hypothetical API, say `Table`. Then content retrieval can be as simple as follows:

```java
Table table = repo.retrieve(selected).as(Table.class).blocking();
```

Now `Listman` can feed the `Table` to its codelist import wizard module.

Sadly, it is not always the case that all installed plugins support the same content API. For example, if our [`virtual-registry`](Initialisation) plugin supports only a `CodelistBean` API from some famous third-party library, retrieval becomes a bit more convoluted:

```java
if (repo.canRetrieve(selected).as(Table.class) {
....repo.retrieve(selected).as(Table.class)...;
}
else if (repo.canRetrieve(selected).as(CodelistBean.class) {
....repo.retrieve(selected).as(CodelistBean.class)...;
}
else
 throw new RuntimeException("cannot retrieve codelist with one of the supported API!");

```

It's now up to `Listman` to reconcile the two APIs with its processing requirements. Keeping up with the example above, it maybe that `Listman` feeds the APIs to different import wizard modules, each of which has been engineered around the peculiarities of the API. It may also be that `Listman` wants to convert `CodelistBan` to `Table` (or vice-versa) and work thereafter only with `Table`.