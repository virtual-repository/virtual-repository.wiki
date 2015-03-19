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

It's now up to `Listman` to reconcile the two APIs with its processing requirements. It may be that `Listman` feeds the APIs to different import wizard modules engineered around the peculiarities of each API. Or it may be that `Listman` wants to convert `CodelistBan` to `Table` (or vice-versa) and work thereafter only with `Table`.

 > **Q: Do I really need to block for content?**

 > **A:** No, like [discovery](Asset Discovery), retrieval can be asynchronous. You have the usual option to "pull" the content when you're ready, e.g.:

>```java
Future<Table> future = repo.retrieve(selected).as(Table.class).withoutBlocking();
...

>...future.get()....
```

> or you can have content "pushed" to your observer:

>```java
import static ....VirtualRepository.*;
...
RetrievalObserver<Table> observer = new RetrievalObserver<Table>(){
    public void onError(Throwable error) {...}
    public void onSuccess(Table table) {...}
});
...
repo.retrieve(selected).as(Table.class).notifying(observer);
```

 > **Q: Can I decide how long to wait for content?**

 > **A:** Yes, again like [discovery](Asset Discovery), you can specify non-default timeouts:

>```java
repo.retrieve(selected).as(Table.class).timeout(Duration.ofSeconds(10))...;
```

> Timeouts are honoured in `blocking()` and `notifying()` modes, in both cases with a `java.util.concurrent.TimeoutException`. If you go `withoutBlocking()`, however, any timeout you may have set is ignored. In these cases, use the "poll"-like overload of `Future.get()` instead, and deal there with the `TimeoutException`.

> **Q: Can I get some help with conversion of content APIs?**

> **A:** The `virtual-repository` cannot help you implement conversions, but it can execute them on your behalf if this makes your code simpler. For example. `Listman` may implement a conversion `CodelistBean`->`Table` as follows:

```java
import static  ....VR.*
...
Transform<CodelistBean,Table> bean2table = transform(sdmx_codelist)
                                          .from(CodelistBean.class)
                                          .to(Table.class)
                                          .with(bean-> {....conversion code...});
```

> then it may "register" it as follows:

>```java
import static  ....VR.*
...
repo.transforms().add(bean2table);
``` 

> now `Listman` has "taught" the `virtual-repository` how to transform between the two APIs on its behalf. Case-based programming is no longer needed and retrieval can return to its simplest form:

```java
Table table = repo.retrieve(selected).as(Table.class)...;
```

> this is of course an advanced topic. The `Transform` mechanism is primarily intended for [extensions and plugins](Applications, Plugins, and Extensions) to simplify your task. You can use to same mechanism and extend the `virtual-repository` yourself whenever the support you find does not stretch far enough.