As far as the `virtual-repository` is concerned, the world contains the following things:

* **repositories** are services that _ingest_ and/or _disseminate_ data assets. Typically, repositories are network services, i.e. expose remote APIs for ingestion and/or dissemination.

* **assets** are datasets held in repositories. Anything worth exchanging can be an asset. Assets have _metadata_ that describes them, and actual _content_.

* **asset types** are exchange formats for assets.

* **asset APIs** are Java APIS for the content of assets.  Assets of a given type are associated with one or more APIs.

 > asset types, asset APIs, and repository APIs, can be widely supported, globally or within certain domains. We say that they are _standard_ (de jure or de facto). The first key idea of the `virtual-repository` is that clients and repository that exchange assets of standard types do not need to know each other.

 > ingestion and dissemination reflect the POV repositories. Clients however _publish_ and _import_ assets. A key idea of the `virtual-repository ` is that the types with which assets are published (imported) by clients do _not_ have to be the same types with which the _same_ assets are ingested (disseminated) by repositories. Intermediaries between clients and repositories can convert between types.


Check out the [[domain objects|Domain Objects]] that model these concepts in code.