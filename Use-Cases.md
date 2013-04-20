# Interactive Import

* client knows how to import data in one of N formats
* client lets users choose what data to import 
* client uses `virtual-repository` to physically access the assets, regardless of provenance
* client _ingests_ in the repository all the assets which are available to the repository in those formats
* client _gets_ from repository descriptions of all the ingested assets
* client shows asset descriptions to users  
* user chooses given asset from description
* client uses asset description to import asset

```
VirtualRepository repo = …

AssetType type1 = …
AssetType type2 = …

repo.ingest(type1,type2);

Iterable<Asset> assets = repo.get()

…build GUI with assets…

```

(tbc)
    