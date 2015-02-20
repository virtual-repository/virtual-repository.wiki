As far as the `virtual-repository` is concerned, the world is made of:

* **repositories** are services that can ingest and/or disseminate assets of one or more types. Typically, repositories are network services, i.e. expose remote APIs for ingestion and/or dissemination; and sometimes, these APIs are standards, globally or within certain domains.

* **assets** are datasets held in repositories. Anything worth exchanging can be an asset. Assets have _metadata_ that describes them, and actual _content_.

 > some terminology: assets that move from clients to repositories are **published** by clients and **ingested** by repositories. Publication reflects the POV clients, ingestion the POV of repositories. Assets that move from repositories to clients are **disseminated** by repositories and **imported* by clients. Import reflects the POV of clients, dissemination the POV of repositories.

* an **asset type** is an exchange format for assets. If it is widely used and supported in a given domain then it is a **standard** within that domain, de jure or de facto.

 > more terminology: an **import type** (**publication type**) is an asset type used by clients to import (publish) an asset. A client may support many. An **ingestion type** (**dissemination type**) is an asset type used by repositories to ingest (disseminate) an asset. A repository may support many.

* in any given exchange between a client and a repository, the publication type and the ingestion type may differ. 

* in any given exchange between a client and a repository, the import type and the dissemination type may differ. 

* an **asset API** is a language type for the content of an asset. The content of an asset of a given type can be processed by clients or repositories with one or more APIs.

Check out the [[domain objects|Domain Objects]] that model these concepts in code.