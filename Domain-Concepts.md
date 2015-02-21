As far as the `virtual-repository` is concerned, the world contains the following things:

* **repositories** are services that _ingest_ and/or _disseminate_ data assets, typically over the network via public or private APIs.

 > a corporate database, a public data gateway, an Sdmx Registry, and an FTP server are representative examples of different classes of repositories. The database may be private and use JDBC as its API. The gateway may be public and expose a custom Rest API. The Registry uses a standard API in statistical domains. The server's API is a global standard.

* **assets** are datasets held in repositories. Anything worth exchanging is an asset. Assets have _metadata_ that describes them, and actual _content_ of course.

 > a codelist, a vocabulary, a set of geographical features, a document, a time series are all examples of assets. A single code, term, feature, observation, or string address are _not_. Assets are for _ coarse-grain_ exchange, and the ` virtual-repository` is not a fine-grain query access mechanism.

* **asset types** are the _forms_ with which assets are exchanged, where a form is any combination of format, schema, and semantics that allows consumers to process the content.

* **asset APIs** are Java APIS for the content of assets.  Assets of a given type are associated with one or more APIs.

 > asset types, asset APIs, and repository APIs, can be widely supported, globally or within certain domains. We say that they are _standard_ (de jure or de facto). The first key idea of the `virtual-repository` is that clients and repository that exchange assets of standard types do not need to know each other.

 > ingestion and dissemination reflect the POV repositories. Clients however _publish_ and _import_ assets. A key idea of the `virtual-repository ` is that the types with which assets are published (imported) by clients do _not_ have to be the same types with which the _same_ assets are ingested (disseminated) by repositories. Intermediaries between clients and repositories can convert between types.


Check out the [[domain objects|Domain Objects]] that model these concepts in code.