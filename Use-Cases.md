Key use cases.

# Interactive Import

* client knows how to import data in one of N formats
* client lets users choose what data to import 
* client uses `virtual-repository` to physically access the data, regardless of provenance

***

* client creates `VirtualRepository` and ingests all relevant `AssetType`s, e.g.:

```
VirtualRepository repo = …

AssetType<CSVAsset> csvTpe = …
AssetType<SDMXAsset> sdmxTpe = …

repo.ingest(csvType,sdmxType);

```

* client obtains from repository descriptions for all the ingested `Asset`s, and shows them to users:  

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

* in alternative to the type analysis above: 
* at initialisation time, client configures `AssetProcessor`s for the relevant types:

```

AssetProcessor<CSVAsset> csvImporter = new AssetProcessor<CSVAsset>() {

   void process(CSVAsset asset) {
      …import csv…
   }
};

AssetProcessor<SDMXAsset> sdmxImporter = …repeat for SDMX …

Processors.add(csvType, csvImporter);
Processors.add(sdmxType, sdmxImporter);

```

* at import time, client simply dispatches assets to the `Processors`: 

```
String id = …extract asset id from request...

Asset asset = repository.get(id);

Processors.process(asset);

```

**TODO**: how client consumes `CSVAsset`, in particular how it obtains the data.


# Interactive Publish

* client knows how to convert the data in one of N formats
* client lets users choose target repository, where each target accepts data in one of the formats
* client uses `virtual-repository` to physically transfer the converted data to target repository

***

**TODO**