

Applications are the primary [clients](Applications, Plugins, and Extensions) of the `virtual-repository`. Let's pick an imaginary one to show what it takes to use the `virtual-repository`:

 > `list-man` is an interactive codelist management app with excellent I/O facilities. Users can upload their own codelists, but also start from codelists stored in remote repositories. In particular they can browse the available codelists and select those they wish to import. Users can also publish the codelists they've created or modified. They can browse all the available repositories and select those they wish to target.`

Codelist discovery, import, and publication in `list-man` are implemented on top of the `virtual-repository`. Let's see how.

## Dependencies

This  comes a single Jar and since `list-man` uses Maven to manage its dependencies we find this one in its `pom.xml`:

```xml
<dependency>
 <groupId>net.smallgears</groupId>
 <artifactId>virtual-repository</artifactId>
 <version>...</version>
</dependency>
```

 > `list-man` has its own internal data model for codelists but knows how to convert between it and external formats. In particular, `list-man` can convert to and from codelists in CSV and SDMX-ML format (an XML-based standard).

In `virtual-repository` jargon, CSV codelists and SDMX codelists are two assets types. There are two extensions of the `virtual-repository` that support these types, `virtual-tabular` and `virtual-sdmx`. These are then additional source dependencies for `list-man`:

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

 > there are many repositories that contain codelists of interest to `list-man` users, including  a relational database and three or four SDMX Registries. The relational database can disseminate its codelists, i.e. can serve as an import source for `list-man`. The SDMX Registries can also ingest codelists, i.e. can serve as sources and sinks for `list-man`.

The database and the SDMX Registries can be connected to the `virtual-repository` via two existing plugins, `virtual-acme` and `virtual-registry`. The first takes codelists in CSV format, the seconds takes and returns them in SDMX format. 

Plugins are *runtime* dependencies for `list-man`:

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

`list-man` the propagates this instance in all sources that need to interact with it.

 > 'list-man` uses Context and Dependency Injection (CDI) to make the repository available wherever it's needed (e.g. using a `@Producer @ApplicationScoped` method). Other applications may use other DI approaches (e.g. Spring, Guice, Dagger, etc), or rely on some factory.

Whether it is created, the `VirtualRepository` instance scans the classpath for the available plugins and finds, among others, `virtual-acme` and `virtual-registry`. It validates them, initialises them and makes them ready for later use. Plugin contribute with one or more `Repository`s. `virtual-acme` contributes a single repository, `virtual-registry` contributes as many repositories as it has been configured to at deployment time.

 > `virtual-registry` is fictional and its configuration is irrelevant here. Typically, plugins look for files in documented locations. 

#Discovery

*in progress*

---------------

Ok, now you have your `VirtualRepository` around you app ready to do some import and publication work.