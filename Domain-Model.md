Domain concepts and their implementation in objects.

# Domain Concepts

* a **repository** is a service that can ingest and disseminate assets of one or more types. Typically it is a network service, i.e. exposes remote APIs for ingestion and/or dissemination.

* an **asset** is any dataset that can be exchanged between repositories and their clients. Assets have metadata that describes them, and actual _content_.

* assets that move from clients to repositories are **published** by clients and **ingested** by repositories. Publication reflects the POV clients, which initiate the exchange. Ingestion reflects the POV of repositories, which participate to the exchange. Publication implies ingestion, not necessary the other way around.

* assets that move from repositories to clients are **disseminated** by repositories and **imported** by clients. Import reflects the POV of clients, which initiate the exchange. Dissemination reflects the POV of repositories, which again participate to the exchange. Import implies dissemination, not necessarily the other way around

* an **asset type** is an exchange format for assets. 

* an asset type which is widely used and supported in a given domain is a **standard** within that domain, de jure or de facto.

* an **import type** is an asset type used by a client to import an asset. A client may support multiple import types.

* a **publication type** is an asset type used by a client to publish an asset. A client may support multiple publication types.

* an **ingestion type** is an asset type type with which a repository ingests an asset. A repository supports at least one ingestion type and may support many.

* a **dissemination type** is an asset type type with which a repository disseminates an asset. A repository supports at least one dissemination type and may support many.

* in any given exchange between a client and a repository, the publication type and the ingestion type may differ. 

* in any given exchange between a client and a repository, the import type and the dissemination type may differ. 

* an **asset API** is a language type for the content of an asset. The content of an asset of a given type can be processed by clients or repositories with one or more APIs.

# Domain Objects

* `VirtualRepository`s have `RepositoryServices` and can: _a)_ discover `Assets` of given `AssetType`s across `RepositoryService`s, _b)_ return the content of discovered `Assets` from the corresponding `RepositoryService`, and _c)_ publish an `Asset`s content to a given `RepositoryService`.

* `Asset`s have a unique identifier, a name, an `AssetType`, a origin/target `Repository`, and optional `Properties`;

* `AssetTypes` have a name;

* `Repositories`s are mutable collections of `RepositoryServices`s, which they can discover;

* `RepositoryServices`s have a qualified name, optional `Properties`, a `Browser`, optional `Reader`s, and optional `Writer`s (but at least one between `Reader`s and `Writer`s);

* `Browser`s are bound to a `RepositoryService` and discover `Asset`s of given `AssetType`s that are available through that service;

* `Reader`s are bound to a `RepositoryService` and retrieve under a given API the data of `Asset`s of a given `AssetType` which are available through that service;

* `Writer`s are bound to a `RepositoryService` and publish `Asset`s of a given `AssetType` through that service, expecting data under a given API;

* `Properties` are mutable collections of `Property`s. 

* `Property`s have a name, a value, and an optional description. 