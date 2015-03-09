Then `Listman` discovers the available codelists:

```java
static import ....Tabular.*
static import ....Sdmx.*

repo.discover().(csv-codelist,sdmx-codelist).now();
```

`csv-codelist` and `sdmx-codelist` are static constants for two `AssetType`s defined in, respectively, `virtual-tabular` and `virtual-sdmx`. 

`AssetType`s drive lookup processes inside the `virtual-repository`. Here, they identify the `virtual-acme` and `virtual-registry` plugins as discovery targets. The plugins carry out the actual requests, each against the repositories they handle, and the `virtual-repository` is simply responsible for coordinating their actions.

Each plugin response with one ore more `Assets`, here describing codelists of either type. The `Asset`s can be pulled out of the `VirtualRepository`, either with a loop:

```java
for (Asset a : repo) {...}
```

or as a stream:

```java
...repo.stream()...
```

`Asset`s have identifiers, descriptive names, and arbitrary key-valued properties. `Listman` extracts this information and builds a UI with it that users can browse to select codelists for import.