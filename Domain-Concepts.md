From the perspective of the `virtual-repository` the world is made of the following things:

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

Check out the [[domain objects|Domain Objects]] that model these concepts in code.