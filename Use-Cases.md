Our main uses cases are those in which your users drive import and publication. For import, they tell you what assets you should import in your application. For publication, they tell you what repository services you should send your application's assets to. In this sense our main use cases are _interactive_.

# Interactive Import

* your application deals with assets of a given semantics, say codelists;
* you know how to import codelists in at least one standard, i.e. have defined transformations from the base APIs of the standards to your application's model of codelists; 
* you have configured and deployed `virtual-repository` plugins for repositories services that can _return_ take codelists in at least one of the standards you support;
* at run-time, you use `VirtualRepository` to discover codelists through the available repository services, and presents them to your users;
* you use the `VirtualRepository` to fetch the content of codelists chosen by your users;
* you then import the fetched content in your application, executing the required transformations;

## Just One Standard

Let us start assuming you support only one standard for codelists, say SDMX.

* you have prepared a transformation from `InputStream`s over SDMX-ML codelist representations to your app's model of codelist, say `MyCodelist`. `InputStream` is one of the base APIs for SDMX, i.e. all plugins that can return codelists in SDMX will know how make their content available as an `InputStream`.

* you deploy `virtual-repository` plugins for two repository services, both of which can return code lists in SDMX. One service targets a specific database in your institution via JDBC. The other can target any SdMX Registry via the SDMX protocols, based on configuration. 

* you configure both plugins, the first with the address and credentials for the JDBC endpoint, the second with similar data for two SDMX Registries, one in your institution and the other in a remote e-Infrastructure. The documentation of each plugin has shown you how to provide configuration. The first plugin requires a properties files, the second an XML file that aligns with a simple schema. Both configuration files are to be placed on the classpath, and you do just that.

* when your application starts, you find a suitable point to instantiate `VirtualRepository`. There a number of ways to do this, the simplest of which is:

```
VirtualRepository repo = new Repository(); 
```

* if you are using dependency injection, you may or may not instantiate `VirtualRepository` explicitly, depending on the DI container of your choice (e.g. Spring, Guice, or CDI), or how you configure it. 

* thus instantiated, the `VirtualRepository` scans the classpath and finds the two plugins that you've deployed.

* elsewhere in your application, you get to the point where you're ready to present your users with codelists available for import. You have a hold on the `repo` instance created above (again through injection, homemade factories, parameter passing, etc.) and ask it to discover all the codelists that are available in SDMX:

```
AssetType sdmxs = SdmxCodelist.type;

int discovered = repo.discover(sdmxs);
```

* `discover()` populates the `repo` with SdmxCodelist objects, each of which describes a codelist;

* you iterate over the contents of `repo`, building a fancy screen for your users which, for each and every codelist, shows name, provenance, and other properties:

```
… discovered … 
for (Asset codelist : repo) {
  …
  …codelist.id()… 
  …codelist.name()…
  …codelist().service().name()… 
    …for (Property p : codelist.properties())
          …p.name()…
          …p.value()…
          …p.description… 
  … 
}
… 
```


* your user chooses a codelist and you retrieve its description from its identifier:

```
String chosenId = …;
Asset asset = repo.lookup(chosenId);
```

* then you retrieve the content of the codelist and send it off to be transformed to `MyCodelist` and imported:

```
   InputStream codelist = repo.retrieve(asset,InputStream.class);
   importFromSdmx(codelist);     //your method
} 
```

## Multiple Standards

* you now want to support CSV in addition to SDMX and have prepared another transformation from an `InputStream's over CSV representations of codelists to your app's model `MyCodelist`.

* you deploy and configure a new `virtual-repository` plugin for an additional repository service which can return codelists in CSV. Again, `InputStream` is one of the base APIs for CSV, i.e. all plugins that can return codelists in CSV will know how make their content available as an `InputStream`.

* you instantiate `VirtualRepository` as above, and when it comes to discover codelists change your code as follows:

```
AssetType sdmxs = SdmxCodelist.type;
AssetType csvs = CsvCodelist.type;

int discovered = repo.discover(sdmxs,csvs);
```

* you build the import screen for your users exactly as above, no changes required. Similarly, you process your user choice as above:

```
String chosenId = …;
Asset asset = repo.lookup(chosenId);
InputStream codelist = repo.retrieve(asset,InputStream.class)
```
* when it comes to transform the `InputStream`, however, you have to dispatch to different transformations, depending on the type of codelist chosen by the user: is the `InputStream` an SDMX-ML representation of a codelist or a CSV representation? 

```
if (asset instanceof SdmxCodelist)
   importFromSdmx(codelist);     //your method
else   
  if (asset instanceof CsvCodelist)
     importFromCsv((CsvCodelist) asset,codelist);     //your method
```

* note that the CSV content of a codelist does not give you enough information to transform the codelist: what's the delimiter character? What's the encoding? Is there a header? etc, etc. CSV is not as self-describing as SDMX-ML, and these questions can only be answered with metadata. Fortuantely, this metadata is carried by the asset, specifically to the type of the asset. For example, the documentation  of `CsvCodelist` shows that its instances have the properties you require. That's why you cast the generic `Asset` to `CSVCodelist` and dispatch it to your transformation along with the content.

## Multiple Standards, Multiple APIs

* the `virtual-repository` offers `Table` API for CSV assets and you want to use base your transformation on that, rather than using a 3rd party library to parse an 'InputStream`.

* everything proceeds as above, except when you are at the point of retrieving codelist content:

```
String chosenId = …;
Asset asset = repo.lookup(chosenId);

if (asset instanceof SdmxCodelist) {
   InputStream codelist = repo.retrieve(asset,InputStream.class)
   importFromSdmx(codelist);     //your method
}
else   
  if (asset instanceof CsvCodelist)
     Table codelist = repo.retrieve(asset,Table.class)
     importFromCsv((CsvCodelist) codelist,codelist);     //your method
```

# Interactive Publish


* your application still deals with codelists;
* you know how to publish codelists in at least one standard, i.e. have defined transformations from your application's model of code lists, `MyCodelist`, to the base APIs of the standards; 
* you have configured and deployed `virtual-repository` plugins for repositories services that can _take_ codelists in at least one of the standards you support;
* at run-time, you use `VirtualRepository` to present the available repository services to your users;
* your uses chooses a codelist in your app and a target repository service;
* you ask the chosen service to publish the chosen codelist, preliminarily performing the required transformation;

## Just One Standard

Like for import, let us assume you one standard to publish codelists, again SDMX.

* again, you have prepared a transformation from your own model of codelist `MyCodelist` to an 'InputStream` over a SDMX-ML representation of code lists. Remember that`InputStream` is one of the base APIs for SDMX, i.e. all plugins that can return codelists in SDMX will know how to publish `InputStream`s over SDMX-ML.

* as above, you deploy and configure `virtual-repository` plugins for repository services that take SDMX codelists. 

* as above, when your application starts, you find a suitable point to instantiate `VirtualRepository`, which scans the classpath and finds the two plugins that you've deployed.

* elsewhere in your application, you get to the point where you're ready to present your users with a screen of available repository services. You have a hold on the `repo` instance created above ask it return all available services which can take SDMX code lists, the SDMX codelist _sinks_:

```
AssetType sdmx = SdmxCodelist.type;

Collection<RepositoryService> sdmxSinks =  repo.sinks(sdmx);
```

* you iterate over the sinks, building a fancy screen for your users which show name and properties of each and every sinks:

```
… 
…sinks.size()… 
for (RepositoryService sink : sdmxSinks) {
    …sink().name()… 
    …for (Property p : singk.properties())
          …p.name()…
          …p.value()…
          …p.description…
}
… 
```

* your user chooses a sink and a codelist;

* you retrieve the codelist as a `MyCodelist` object, using whatever mechanisms are available in your app, and transform it to an `InputStream` over a SDMX-ML representation of the list;

```
String codelistId = …
MyCodelist codelist = …codelistId… 
InputStream sdmxStream =  publishToSdmx(codelist);
```

* you retrieve the chosen sink from `repo`, using its identifier:

```
String sinkId = …;
RepositoryService sink = repo.services().lookup(sinkId);
```

* you use the sink to build an `SdmxCodelist` asset:

```
SdmxCodelist asset = new SdmxCodelist(sink);
```

* finally you publish the asset with its content:

```
repo.publish(asset, sdmxStream); 

```

## Multiple Standards

* you now want to publish in CSV in addition to SDMX, and have prepared another transformation from `MyCodelist` to an `InputStream's over a CSV representations of the codelists.

* you deploy and configure new `virtual-repository` plugins for additional repository services which can return codelists in CSV. Again, `InputStream` is one of the base APIs for CSV, i.e. all plugins that can take CSV codelists will know how get their content from `InputStream`s.

* you instantiate `VirtualRepository` as above, and when it comes to find relevant sinks your code changes as follows:

```
AssetType sdmx = SdmxCodelist.type;
AssetType csv = CsvCodelist.type;

Collection<RepositoryService> sinks = repo.sinks(sdmx,csv);
```

* you build the publish screen for your users exactly as above, no changes required. Similarly, you process your user choice as above:

```
String codelistId = …
MyCodelist codelist = …codelistId… 
String sinkId = …;
RepositoryService sink = repo.services().lookup(sinkId);
```

* when it comes to transform the codelist however, should you transform to SDMX or CSV? If the sink supports both, it's your preference, choose the more expressive. But the sink may support only one format, you do not know what the user selected. So, you ask the sinks itself:

```
InputStream stream = null;
Asset asset = null;
if (sink.takes(sdmx)) {
 asset = new SdmxCodelist(sink);
 stream =  publishToSdmx(codelist); 
}
else {
   asset = new CSVCodelist(….);
   stream =  publishToCsv(codelist);
}
```

* finally you publish the asset with whatever stream you produced:

```
repo.publish(asset, stream); 
```

## Multiple Standards, Multiple APIs

* * the `virtual-repository` offers `Table` API for CSV assets and you want to use base your transformation on that, rather than using a 3rd party library to produce an 'InputStream`.

* everything proceeds as above, except when you are at the point of transforming the codelist content:

```
if (sink.takes(sdmx)) {
 SdmxCodelist list = new SdmxCodelist(sink);
 InputStream sdmxStream =  publishToSdmx(codelist); 
 repo.publish(asset,sdmxStream);
}
else {
   CsvCodelist list = new CSVCodelist(….);
   Table csvTable =  publishToCsv(codelist);
   repo.publish(asset,csvTable);
}
```