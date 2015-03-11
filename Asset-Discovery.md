Our fictional application, `Listman`, has properly properly [initialised](Initialisation) the `virtual-repository` and can now concentrate on _asset discovery_. 

> discovery can be repeated many times. `Listman` performs it at startup, right after the initialisation of the `virtual-repository`. It performs it again if and when users want to "refresh" the list of available assets.

Discovery in this case is all about codelists, those available in the repositories that `virtual-acme` and `virtual-registry` have "plugged in" the `virtual-repository`. And it's easily done:

> ```java
 static import ....Tabular.*
 static import ....Sdmx.*

int newones = repo.discover().(csv-codelist,sdmx-codelist).blocking();
```

`csv-codelist` and `sdmx-codelist` are static constants for the two asset types `Listman` cares about. 

> The constants are defined in `virtual-tabular` and `virtual-sdmx`, respectively.  These are the `virtual-repository` [extensions](Applications, Plugins, and Extensions) that allow `Listman`, `virtual-acme`, and `virtual-registry` to speak consistently about codelists.

Asset types are modelled as `AssetType` instances. There's really not much to say about theme: they have names and little more. Their role is important, though, because they tell the `virtual-repository` to target only the repositories that can disseminate assets of those type. 

> for `Listman`, these include the repositories contributed by  the`virtual-acme` and `virtual-registry` plugins .  The `virtual-repository` delegates discovery to these plugins (in parallel), and simply collects the assets that they find in the target repositories.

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

