Key use cases.

# Interactive Import

* client deals with assets of a given semantics, say codelists;
* client knows how to import codelists in one of N formats, say CSV and SDMX; 
* client configures and deploys `virtual-repository` plugins for a couple of repositories that contains code lists, where the plugins can disseminate the codelists in CSV and/or SDMX;
* at run-time, client uses `VirtualRepository` to physically discover codelists from the repositories, and presents them to users;
* user chooses a codelist and the client uses `VirtualRepository` to fetch its content;
* client imports the fetched codelist;

***

* client creates a `VirtualRepository` and discovers all the codelists he can import, e.g.:

```
VirtualRepository repo = …

AssetType<CsvCodelist> csvs = CsvCodelist.type;
AssetType<SdmxCodelist> sdmxs = SdmxCodelist.type;

Iterable<? extends Asset> codelists = repo.discover(csvType,sdmxType);

```

* client obtains builds a screen with the discovered codelists, and shows them to users:  

```
…build screen with assets…

```

* user chooses a given codelist 
* client retrieves codelist metadata:

```

String id = …extract codelist id from request...

Asset asset = repository.lookup(id);

```

* client retrieves codelist content under type-specific APIs, knowing that any plugin that supports a given type will need to support those APIs:

```
if (asset instanceof CSVCodelist) {
    Table table = repository.retrieve(asset,Table.class)
    clientimportCSV((CSVCodelist) asset,table);  // a client function
}
else if (asset instanceof SdmxCodelist) {
   SdmxBeans beans = repository.retrieve(asset,SdmxBeans.class)
   clientimport((SdmxCodelist) asset,beans);     // a client function
} 

```

*

# Interactive Publish

* client knows how to transform the data in one of N formats
* client lets users choose target repository, where each target accepts data in one of the formats
* client uses `virtual-repository` to publish the transformed data to target repository

***

* client retrieves all available `RepositoryService`s and shows them to user along with publishable assets

```

VirtualRepository repository = …

Repositories services = repository.services();

…build screen with services and assets…

```

* user chooses a repository service and an asset to publish
* client lookups asset and service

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