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

* `Repository`s have names, properties, zero or more `Reader`s, zero or more `Writer`s. 

* `Reader`s find `Asset`s of a given `AssetType` and can fetch their data in a given API.