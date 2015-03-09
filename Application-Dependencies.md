## Dependencies

The `virtual-repository` comes in a single Jar. Since `Listman` uses Maven to manage its dependencies we find this one in its `pom.xml`:

```xml
<dependency>
 <groupId>net.smallgears</groupId>
 <artifactId>virtual-repository</artifactId>
 <version>...</version>
</dependency>
```

 > `Listman` has its own internal data model for codelists but knows how to convert between it and external formats. In particular, `list-man` can convert to and from codelists in CSV and SDMX-ML format (an XML-based standard).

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