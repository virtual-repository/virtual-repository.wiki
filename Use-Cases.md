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

if (asset instanceof CSVAsset) {
     CSVAsset csv = (CSVAsset) asset;
     …import csv…
}
else if (asset instanceof SDMXAsset) {
    SDMXAsset sdmx = (SDMXAsset) asset;
     …import sdmx…
} 

```

* as a more elegant alternative to the type analysis above, client registers type-specific `AssetProcessor`s with `ProcessorRegistry` at initialisation time:

```

AssetProcessor<CSVAsset> csvImporter = new AssetProcessor<CSVAsset>() {

   void process(CSVAsset asset) {
      …import csv…
   }
};

AssetProcessor<SDMXAsset> sdmxImporter = …repeat for SDMX …

ProcessorRegistry.add(new CSV(), csvImporter);
ProcessorRegistry.add(new SDMX(), sdmxImporter);
```

* client then dispatches assets to `ProcessorRegistry` at import time

```
String id = …extract asset id from request...

Asset asset = repository.get(id);

ProcessorRegistry.process(asset);

```