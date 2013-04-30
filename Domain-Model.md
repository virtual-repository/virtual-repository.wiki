Domain concepts and their implementation in objects.

# Domain Concepts

* a **repository** is a service that can ingest and disseminate assets of one or more types. Typically, it is a network service.

* an **asset** is a dataset that can be exchanged between repositories and their clients. Assets have metadata and data.

* assets that move from clients to repositories are **published** by clients and **ingested** by repositories. Publication reflects the perspective of clients, who initiate the exchange. Ingestion reflects the perspective of repositories. Publication implies ingestion.

* assets that move from repositories to clients are **disseminated** by repositories and **imported** by clients. Import reflects the perspective of clients, who initiate the exchange. Dissemination reflects the perspective of repositories. Import implies dissemination.

* an **asset type** is an exchange format for assets. 

* an **import type** or a **publication type** is a type with which assets can be imported or published by clients. Clients may support multiple import and publication types.

* an **ingestion type** or a **dissemination type** is a type with which assets can be ingested or disseminated by repositories. Repositories support at least one ingestion type and one dissemination types, they may support more of each.

* publication types and ingestion types may differ. 

* import types and dissemination types may differ. 

* an **asset API** is a language type for asset data. An asset of a given type can be processed with one or more APIs.

# Domain Objects

* `VirtualRepository`s have `RepositoryServices`. They can discover `Assets` of given `AssetType`s and return them. They can retrieve the data of `Asset`s under a given API, and they can publish an `Asset`s with their data.

* `Asset`s have an identifier, a name, an `AssetType`, a `Repository`, and optional `Properties`;

* `AssetTypes` have a name;

* `Repositories`s are mutable collections of `RepositoryServices`s, which they can discover;

* `RepositoryServices`s have a name, optional `Properties`, a `Browser`, optional `Reader`s, and optional `Writer`s;

* `Browser`s are bound to a `RepositoryService` and discover `Asset`s of given `AssetType`s that are available through those services;

* `Reader`s are bound to a `RepositoryService` and retrieve under a given API the data of `Asset`s of a given `AssetType` which are available through that service;

* `Writer`s are bound to a `RepositoryService` and publish `Asset`s of a given `AssetType` through that service, expecting data under a given API;

* `Properties` are mutable collections of `Property`s. 

* `Property`s have a name, a value, and an optional description. 
