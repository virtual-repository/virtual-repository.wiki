The `virtual-repository` comes in a single Jar. Since `Listman` uses Maven to manage its dependencies we find this one in its `pom.xml`:

```xml
<dependency>
 <groupId>net.smallgears</groupId>
 <artifactId>virtual-repository</artifactId>
 <version>...</version>
</dependency>
```

This brings in most of the API `Listman` needs, but not all of it. What's missing are the [extensions](Applications, Plugins, and Extensions) for the kind of assets that `Listman` works with: codelists.

 > `Listman` has its own internal data model for codelists but knows how to convert between it and external formats. In particular, `Listman` can convert to and from codelists in CSV and SDMX-ML format (an XML-based standard).

In `virtual-repository` jargon, CSV codelists and SDMX codelists are two [asset types](Domain Concepts). Let's assume there exist two hypothetical extensions of the `virtual-repository` that support these types, say `virtual-tabular` and `virtual-sdmx`. In we look further in `Listman`s `pom.xml`, we do find them:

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

And *now* we're done.