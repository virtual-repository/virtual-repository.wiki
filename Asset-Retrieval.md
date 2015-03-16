After [discovering](Asset Discovery) relevant codelists, our [`Listman`](Application API) application renders a UI whereby users can browse codelists and select them for import. 

When one codelist is selected, `Listman` can look it up with the `virtual-repository`:

```java
String id = ...retrieve identifier from user selection...
...
Asset selected = repo.lookup(id);
```

and ask for its content to be retrieved in some [content API](Domain Concept). Which API should that be? Ideally, whatever API `Listman` wants to work with, provided that it "makes sense" for codelists and that it is supported by the `virtual-repository`.

Here's a key concept now. Out of the box, the `virtual-repository` does not support any content API. Content APIs are _defined_ by extensions, and must be supported by the plugin that discovered the asset in some repository and that will be asked to retrieve its content from that same repository. 

In our case, let us imagine that our [`virtual-tabular`](Initialisation) extension defines a `Table` API for codelists, and that both our [`virtual-acme`](Initialisation) and [`virtual-registry`](Initialisation) plugins support it. Then content retrieval is as simple as follows:

```java
Table table = repo.retrieve(selected,Table.class);
```

---------------