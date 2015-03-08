

Applications are the primary [clients](Applications, Plugins, and Extensions) of the `virtual-repository`. Let's pick an imaginary one to show what it takes to use the `virtual-repository`:

 > `list-man` is an interactive codelist management app with excellent I/O facilities. Users can upload their own codelists, but also start from codelists stored in remote repositories. In particular they can browse the available codelists and select those they wish to import. Users can also publish the codelists they've created or modified. They can browse all the available repositories and select those they wish to target.`

Codelist discovery, import, and publication in `list-man` are implemented on top of the `virtual-repository`. 

## Dependencies

The `virtual-repository` comes in a single Jar. Since `list-man` uses Maven to manage its dependencies we find this one in its `pom.xml`:

```xml
<dependency>
 <groupId>net.smallgears</groupId>
 <artifactId>virtual-repository</artifactId>
 <version>...</version>
</dependency>
```

 > `list-man` has its own internal data model for codelists but knows how to convert between it and external formats. In particular, `list-man` can convert to and from codelists in CSV and SDMX-ML format (an XML-based standard).

In `virtual-repository` jargon, CSV codelists and SDMX codelists are two assets types. There are two extensions of the `virtual-repository` that support these types, `virtual-tabular` and `virtual-sdmx`. We then find additional source dependencies for `list-man`:

```xml
<dependency>
 <groupId>net.smallgears</groupId>
 <artifactId>virtual-tabular</artifactId>
 <version>...</version>
</dependency>

<dependency>
 <groupId>net.smallgears</groupId>
 <artifactId>virtual-sdmx</artifactId>
 <version>...</version>
</dependency>
```

 > there are many repositories that contain codelists of interest to `list-man` users, including  a relational database and three or four SDMX Registries. The relational database can disseminate its codelists, i.e. serves as an import source for `list-man`. The SDMX Registries can also ingest codelists, i.e. serve as sources and/or sinks for `list-man`.

The database and the SDMX Registries can be connected to the `virtual-repository` via two existing plugins, `virtual-acme` and `virtual-registry`. The first takes codelists in CSV format, the seconds takes and returns them in SDMX format. 

We found plugins as *runtime* dependencies for `list-man`:

```xml
<dependency>
 <groupId>...</groupId>
 <artifactId>virtual-acme</artifactId>
 <version>...</version>
 <scope>runtime</scope>
</dependency>

<dependency>
 <groupId>net.smallgears</groupId>
 <artifactId>virtual-sdmx</artifactId>
 <version>...</version>
 <scope>runtime</scope>
</dependency>
```

## Preliminaries

Somewhere in its sources, `list-man` creates a `VirtualRepository` instance:

```java
static import ....VR.*;
...
VirtualRepository repo = repository();
```

 > `VirtualRepository` is an interface and `list-man` can mock it at will to drive its tests.

`list-man` propagates this instance in all sources that need to interact with it.

 > for this, 'list-man` uses Context and Dependency Injection (CDI). Other applications may use other DI approaches (e.g. Spring, Guice, Dagger, etc), or else rely on some factory.

At this point, the `VirtualRepository` instance scans the classpath for the available plugins and finds, among others, `virtual-acme` and `virtual-registry`. It validates them, initialises them and makes them ready for later use. 

Plugin contribute with one or more `Repository`s. `virtual-acme` contributes a single repository, `virtual-registry` contributes as many repositories as specified in its configuration.

 > `virtual-registry` is fictional and its configuration is irrelevant here. Typically, plugins look for files in well-documented locations when they're first initialised by the `virtual-repository`. 

#Discovery

Then `list-man` discovers the available codelists:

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

`Asset`s have identifiers, descriptive names, and arbitrary key-valued properties. `list-man` extracts this information and builds a UI with it that users can browse to select codelists for import.

## Import

When a user selects a codelist, `list-man` can lookup the corresponding asset:

```java
String id = ...
...
Asset selected = repo.lookup(id);
```

and ask for its content to be retrieved.

*tbc...*

---------------