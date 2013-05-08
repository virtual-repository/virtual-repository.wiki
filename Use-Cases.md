Our main uses cases are those in which your users drive import and publication. For import, they tell you what assets they want to import in your application. For publication, they tell you what repository services they want you to send the assets available in your application.  So our main use cases are interactive.

# Interactive Import

* your application deals with assets of a given semantics, say codelists;
* you know how to import codelists in at least one standard, i.e. have defined transformations from the base APIs of the standards to your application's model of codelists; 
* you have configured and deployed `virtual-repository` plugins for repositories services that can return and/or take codelists in at least one of the standards you support;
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

* thus instantiated, the `VirtualRepository` scans the classpath and finds the two plugging that you've developed.

* elsewhere in your application, you get to the point where you're ready to present your users with codelists available for import. You have a hold on the `repo` instances created above (again through injection, homemade factories, parameter passing, etc.) and ask it to discover all the codelists that are available in SDMX:

```
AssetType sdmxs = SdmxCodelist.type;

int discovered = repo.discover(sdmxs);
```

* `discover()` populates the `VirtualRepository` with SdmxCodelist objects, each of which describes a codelist;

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
Asset asset = repository.lookup(chosenId);
```

* then you retrieve the content of the codelist and send it off to be transformed to `MyCodelist` and imported:

```
   InputStream codelist = repository.retrieve(asset,InputStream.class);
   importFromSdmx(codelist);     //your method
} 
```

## Multiple Standards

* you know want to support CSV in addition to SDMX and have prepared another transformation from an `InputStream's over CSV representations of codelists to your app's model `MyCodelist.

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
Asset asset = repository.lookup(chosenId);
InputStream codelist = repository.retrieve(asset,InputStream.class)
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
Asset asset = repository.lookup(chosenId);

if (asset instanceof SdmxCodelist) {
   InputStream codelist = repository.retrieve(asset,InputStream.class)
   importFromSdmx(codelist);     //your method
}
else   
  if (asset instanceof CsvCodelist)
     Table codelist = repository.retrieve(asset,Table.class)
     importFromCsv((CsvCodelist) codelist,codelist);     //your method
```

# Interactive Publish

* client deals with assets of a given semantics, say codelists;
* client knows how to transform code lists in one of N publication types, say CSV and SDMX;
* client configures and deploys `virtual-repository` plugins for a couple of repositories that contains code lists, where the plugins can ingest the codelists in CSV and/or SDMX;
* at run-time, client uses `VirtualRepository` to discover the repositories and shows them to user along with publishable codelists;
* user picks a codelist and a repository;
* client transforms the codelist in one of the publication types supported by the target repository
* client uses `VirtualRepository` to publish the transformed codelist in target repository

***

* client retrieves all available `RepositoryService`s and shows them to user along with publishable assets

```

VirtualRepository repository = …

Repositories services = repository.services();

…build screen with services and assets…

```

* user chooses a repository service and a codelist to publish;
* client lookups asset and service:

```

String id = …extract asset id from request...
QName service = …extract service name from request…

ClientAsset clientAsset = clientlookup(id);        // a client function, a client type
RepositoryService service = repository.services().lookup(name);

```

* client builds `Asset` to publish:

```

String id = …   //an identifier for the new asset
QName name = …   //a name for the new asset
CSV asset = new CSV(id,name,service); 

```

* optionally, client configures publication properties on `Asset` to publish:

```
asset.properties().add(...) ;
... 

```

* client transforms data in given API:

```
SomeAPI data = transform(clientAsset);    // a client function

```

* client publishes transformed data:

```
repository.publish(asset, data); 

```