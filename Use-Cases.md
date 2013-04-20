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
--- initialise repository --- 

VirtualRepository repo = …

CSV csvAssets = …
SDMX sdmxAssets = …

repo.ingest(type1,type2);

--- build import screen --- 

Iterable<Asset> assets = repo.get()

…build screen with assets…

--- import asset --- 

String assetID = …extract asset id from request...
String assetTypeName= …extract asset id from request... 

CSV type1 = …reconstitute type from assetTypeName…

CSVAsset asset = repository.get(assetId,CSV);

…import CSVAsset…

```
