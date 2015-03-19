
Our hypothetical `Listman` application knows how to [discover](Asset Discovery) codelists and [retrieve](Asset Retrieval) their content. As this content is imported, users can change it with all the facilities that `Listman` offers. 

At some point, the codelists mature into new versions which need to leave `Listman` and travel towards repositories whence they can be disseminated further to the whole wide world. Users speak of _publication_.

Publication requires a target repository and `Listman` want its users to select it from a list of possibilities. To build this list, `Listman` interacts with the `virtual-repository`:


```java
for (Repository remote : repo.repositories()) {
...create list..
}
```

> Repository names, their named properties, and the asset types supported for publication are all pieces of information that `Listman` can extract from `Repository` objects and use to build the list.

Once users select a target repository and one of the publication types it supports, say `csv-codelist`, `Listman` can prepare a new asset and bind it to the target repository:

```java
import static ...VR.*;
...
String targetId = "....id of selected target...";
Repository target = repo.repositories.lookup(targetId);

Asset newasset = asset().name("..").of(csv-codelist).in(target);
```

The next step is to prepare the codelist *content* for publication. For `Listman`, this means to convert its own internal data model of codelists into a content API that the `virtual-repository` supports.

As for [retrieval](Asset Retrieval), the virtual-repository does not support any content API out of the box. Content APIs are supported by the plugin that manages the target repository. Let us then assume that plugin is our hypothetical [`virtual-acme`](Initialisation) and that it supports `Table` as a publication APIs for `csv-codelists`. Publication then becomes as simple as follows:

```java
Table table = ...result of conversion...;
...
repo.publish(newasset).with(table).blocking();
```

> Yes, publication differs from [discovery](Asset Discovery) and [retrieval](Asset Retrieval) in that you have to become aware of specific repositories underlying the `virtual-repository`.  The operation is "less abstract", the `virtual-repository` cannot hide the location of the data. However, it can still hide communication details and requirements, reducing publication to a far simpler and more reusable task of API conversion. 

 > **Q: Do I really need to wait for the outcome?**

 > **A:** No, like [discovery](Asset Discovery) and [retrieval](Asset Retrieval), publication can be asynchronous. You have the usual option to "pull" an acknowledgement:

>```java
Future<?> future = repo.publish(newasset).with(table).withoutBlocking();
...

>...future.get()....
```

> or you can have the acknowledgment "pushed" to your observer:

>```java
import static ....VirtualRepository.*;
...
PublicationObserver observer = new PublicationObserver(){
    public void onError(Throwable error) {...}
    public void onSuccess() {...}
});
...
repo.publish(newasset).with(table).notifying(observer);
```

 > **Q: Can I decide how long to wait for an acknowledgement?**

 > **A:** Yes, again like [discovery](Asset Discovery) and [retrieval](Asset Retrieval), you can specify non-default timeouts:

>```java
repo.publish(newasset).with(table).timeout(Duration.ofSeconds(10))...;
```

> Timeouts are honoured in `blocking()` and `notifying()` modes, in both cases with a `java.util.concurrent.TimeoutException`. If you go `withoutBlocking()`, however, any timeout you may have set is ignored. In these cases, use the "poll"-like overload of `Future.get()` instead, and deal there with the `TimeoutException`.

 
> **Q: What if I cannot use the same content API with all possible targets?**

> **A:** Like for [retrieval](Asset Retrieval), you need to engage in case-based programming:

>```java
if (repo.canPublish(newassets).as(Table.class)) {
Table table = ......result of conversion...;
...repo.publish(newassets).with(table)...
}
else if (repo.canPublish(newassets).as(CodelistBean.class)) {
CodelistBean bean = ......result of conversion...;
...repo.publish(newassets).with(bean)...
}
else if 
  ...
else 
 throw new RuntimeException("cannot publish codelist with any of the supported API!");
```

> of course, you still need to implement multiple conversions in this case. The good news is that the `virtual-repository` offers facilities that help plugins to converge towards a few key standards. In practice, you should find that case-based programming is seldom needed.