# Interactive client

* client knows how to import data in one of N formats
* client lets users choose what data to import 
* client uses `virtual-repository` to physically access the assets, regardless of provenance
* client _ingests_ in the repository all the assets which are available to the repository in those formats
* client obtains from repository descriptions of all the ingested assets and shows them to users  
* user chooses given asset for import from its description
* client asks repository for given asset
* client uses asset description to import asset