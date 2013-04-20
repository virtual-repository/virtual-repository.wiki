Key use cases.

# Interactive Import

* client knows how to import data in one of N formats
* client lets users choose what data to import 
* client uses `virtual-repository` to physically access the assets, regardless of provenance

## configure repository

* client creates repository
* client _ingests_ in repository all assets in relevant formats

```
static AssetType<?>[] types = new AssetTypes<?>[] {new CSV(),new SDMX()};
…

VirtualRepository repo = …

repo.ingest(types);
```

## inspect repository

* client _gets_ from repository descriptions of all the ingested assets
* client shows asset descriptions to users  

```

Iterable<Asset> assets = repo.get()

…build screen with assets…

```

## import

* user chooses given asset from description
* client uses asset description to import asset

```

String assetID = …extract asset id from request...
String assetTypeName= …extract asset id from request... 

CSV csv = …reconstitute type from assetTypeName…

CSVAsset asset = repository.get(assetId,csv);

…import CSVAsset…

```