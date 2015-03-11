Now that [`Listman`](Application API) has [initialised](Initialisation) the `virtual-repository` it can concentrate on _asset discovery_. 

> This is not necessarily a one-shot process, applications can discover and re-discover assets at any time. `Listman` performs it at startup, so that assets are ready for import when users show up. It does it again whenever users want to "refresh" the list of importable assets.

`Listman` wants to know about all the codelists it can handle: CSV codelists and SDMX codelists. So it asks to discover assets of two typesm and wait until it has them:

```java
import static  ....Tabular.*
import static ....Sdmx.*
...
repo.discover(csv-codelist,sdmx-codelist).blocking();
```

Here `csv-codelist` and `sdmx-codelist` are static constants for the two types. They tell the `virtual-repository` to target only repositories that can disseminate them. The `virtual-repository` finds the plugins that provided those repositories, and tells them (all at the same time) to go there and fetch the assets. 

The process returns with the number of newly discovered assets, in case it's worth showing to user or acting upon in some other way: 

```java
int newAssets = repo.discover(csv-codelist,sdmx-codelist).blocking();
```

The assets themselves remain in the `VirtualRepository` instance.`Listman` can pull them out with a loop:

```java
for (Asset a : repo) {...}
```

or as a stream:

```java
...repo.stream()...
...repo.parallelStream()...
```

Each `Asset` has an identifier and a name, as well as zero or more key-valued properties. `Listman` extracts this information and builds the UI that users browse to select codelists for import.

> **Q: Do I  really need to wait for discovery to complete?**

> **A:** No, if you ask differently:

> ```java
Future<Integer> future = repo.discover().(csv-codelist,sdmx-codelist).notBlocking();
```
> you can now keep going about your business and wait for the output later, when you are ready for it.

>-----------------

> **Q: Is there a timeout I can control?**

> **A:** There is a default timeout but you can override it:

> ```java
import static java.time.Duration.*;
...
repo.discover().(csv-codelist,sdmx-codelist).timeout(ofSeconds(10).blocking();
```
> the timeout is a maximum idle time, i.e. longest time in which no new assets are discovered. If that expires, discovery returns with whatever assets have come back so far. 

> ---------------
> **Q: Can I restrict further the target repositories?**

> **A:** Yes:

> ```java
Repository repo1, repo2, ... ;
...
repo.discover().(csv-codelist,sdmx-codelist).over(repo1,repo2,..).blocking();
```
--------------
> **Q: What happens if one or more repositories fail?**

> **A:** The error is logged, but the process continues. Failing repositories do not contribute assets.