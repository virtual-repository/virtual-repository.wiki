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

* in alternative to the type analysis above: client registers `AssetProcessor`s with a `ProcessorRegistry` at initialisation time:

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

* at import time, client dispatches assets to `ProcessorRegistry` which calls back the `AnnotationProcessor` associated with the type of the assets: 

```
String id = …extract asset id from request...

Asset asset = repository.get(id);

ProcessorRegistry.process(asset);

```