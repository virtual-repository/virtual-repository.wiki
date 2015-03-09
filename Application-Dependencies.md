The `virtual-repository` comes in one Jar. 

As `Listman`, our [hypothetical application](Application API), uses Maven to manage its dependencies we find this one in its `pom.xml`:

```xml
<dependency>
 <groupId>net.smallgears</groupId>
 <artifactId>virtual-repository</artifactId>
 <version>...</version>
</dependency>
```

This brings in most of the API `Listman` needs, though not all of it. What's missing are the [extensions](Applications, Plugins, and Extensions) for the kind of assets that `Listman` works with: codelists.

 > `Listman` has its own internal data model for codelists but knows how to convert between it and external formats. In particular, `Listman` can convert to and from codelists in CSV and SDMX-ML format (an XML-based standard).

In `virtual-repository` jargon, CSV codelists and SDMX codelists are two [asset types](Domain Concepts). Let's assume there exist two hypothetical extensions of the `virtual-repository` that support these types, say `virtual-tabular` and `virtual-sdmx`. In we look further in `Listman`s `pom.xml`, we find:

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

Now the `virtual-repository` can deal with codelists, but doesn't know yet where to find a single one. What we miss is some [repositories](Domain Concepts):

 > there are many repositories that contain codelists of interest to `Listman` users, including  a relational database within the enterprise and three or four SDMX Registries outside the enterprise. The relational database can disseminate its codelists, i.e. serves as an import source for `Listman`. The SDMX Registries can also ingest codelists, i.e. serve as sources and/or sinks for `Listman`.

Let's assume again that the database and the SDMX Registries can be connected to the `virtual-repository` via two [plugins](Applications, Plugins, and Extensions), say `virtual-acme` and `virtual-registry`. The first takes codelists in CSV format, the seconds takes and returns them in SDMX format. Scrolling further down `pom.xml` we find:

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

Note these are `runtime` dependencies for `Listman`. Plugins need to be available on the classpath but `Listman` will not see their APIs. They will be [picked and used](Initialisation) by the `virtual-repository`. 

> **Q: Are all plugins always ready for use?**.

> No, most plugins need to be configured first and those that don't need to, can. `virtual-acme` and `virtual-registry` are so invented that speaking of their configuration is just a step too much. Most real plugins, however, document clearly where their configuration can be and what it can contain. For example, `virtual-registry` would likely require the addresses of all the SDMX Registries it needs to connect to. The `virtual-repository` encourages plugins to share a common approach to configuration (e.g. same default file locations, same location customisation mechanisms, and same configuration formats). 

And *now* we're done.