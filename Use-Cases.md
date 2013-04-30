Key use cases.

# Interactive Import

* client knows how to import data in one of N formats
* client lets users choose what data to import 
* client uses `virtual-repository` to physically access the data, regardless of provenance

***

* client creates `VirtualRepository` and discover all relevant `AssetType`s, e.g.:

```
VirtualRepository repo = …

AssetType<CSV> csvTpe = …
AssetType<SDMX> sdmxTpe = …

discover(csvType,sdmxType);

```

* client obtains from repository all the discovered `Asset`s, and shows them to users:  

```
Iterable<Asset> assets = repo.get()

…build screen with assets…

```

* user chooses given asset 
* client retrieves asset data

```

String id = …extract asset id from request...

Asset asset = repository.lookup(id);

SomeAPI data = repository.retrieve(asset,SomeAPI.class);

if (asset instanceof CSV)
    clientimportCSV((CSV) asset,data);  // a client function

else if (asset instanceof SDMX) {
   clientimport((SDMX) asset,data);     // a client function
} 

```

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