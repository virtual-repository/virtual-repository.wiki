Key use cases.

# Interactive Import

* client knows how to import data in one of N formats
* client lets users choose what data to import 
* client uses `virtual-repository` to physically access the assets, regardless of provenance

***

* client creates repository
* client _ingests_ in repository all assets in relevant formats

```
static AssetType<?>[] types = new AssetTypes<?>[] {new CSV(),new SDMX()};
…

VirtualRepository repo = …

repo.ingest(types);
```

* client _gets_ from repository descriptions of all the ingested assets
* client shows asset descriptions to users  

```

Iterable<Asset> assets = repo.get()

…build screen with assets…

```

* user chooses given asset from description
* client uses asset description to import asset

```

String id = …extract asset id from request...

Asset asset = repository.get(id);

switch (asset.type()) {
  
  case CSV.TYPE :
     CSVAsset csv = (CSVAsset) asset;
     …import csv…
    break;

  case SDMX.TYPE :
     SDMXAsset sdmx = (SDMXAsset) asset;
     …import sdmx…

}

```

type-analysis is clunky, must do better than that...