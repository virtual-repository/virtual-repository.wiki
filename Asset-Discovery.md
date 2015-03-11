[`Listman`](Application API) has properly properly [initialised](Initialisation) the `virtual-repository` and can now concentrate on _asset discovery_. 

> This is not a one-shot process, applications can discover and re-discover assets at any time. `Listman` performs it at startup, right after the initialisation of the `virtual-repository`, so assets are ready for import when users show up. It does it again if and when users want to "refresh" the list of importable assets.

`Listman` wants all the codelists it can handle, i.e. CSV codelists and SDMX codelists. So it waits until it has them:

```java
static import ....Tabular.*
static import ....Sdmx.*

repo.discover(csv-codelist,sdmx-codelist).blocking();
```

Here `csv-codelist` and `sdmx-codelist` are static constants for the two asset types `Listman` cares about. 

> These constants are defined in `virtual-tabular` and `virtual-sdmx`, the [extensions](Applications, Plugins, and Extensions) that we assumed to support the two asset types.

There's really not much to say about asset types: they have a name and little else. Their role is important, though. They tell the `virtual-repository` to target only the repositories that can disseminate assets of those type. The `virtual-repository` finds which plugins handle those repositories, and tells them (all at the same time) to go there and fetch the assets. Finally, it collects what they return with.

Discovery returns with the number of newly discovered assets. This is information worth showing users (e.g. at refresh time) or acting upon in some other way. 

Where are the actual assets? _In_ the `VirtualRepository` instance.`Listman` can pull them out with a loop:

```java
for (Asset a : repo) {...}
```

or as a stream:

```java
...repo.stream()...
```

`Asset`s have identifiers, descriptive names, and arbitrary key-valued properties. `Listman` extracts this information and builds a UI with it that users can browse to select codelists for import.


> **Q:** The code above implies `blocking()`, do I really have to?

> **A:** No, if you ask differently:

> ```java
Future<Integer> future = repo.discover().(csv-codelist,sdmx-codelist).notBlocking();
```
> You can now keep going about your business and block for the output only when you are ready ()
