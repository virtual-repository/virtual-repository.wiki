As far as the `virtual-repository` is concerned, the world contains the following things:

* **repositories** are services that _ingest_ and/or _disseminate_ data assets, typically over the network via public or private APIs.

 > a corporate database, a public data gateway, an Sdmx Registry, and an FTP server are representative examples of different classes of repositories. The database may be private and use JDBC as its API. The gateway may be public and expose a custom Rest API. The Registry uses a standard API in statistical domains. The server's API is a global standard.

* **assets** are datasets held in repositories. Anything worth exchanging is an asset. Assets have _metadata_ that describes them, and actual _content_ of course.

 > a codelist, a vocabulary, a set of geographical features, a a time series, and a document are all examples of assets. A single code, term, feature, observation, or string are _not_. Assets are for _coarse-grain_ exchange, and the `virtual-repository` is not for fine-grain querying.

* **asset types** are the _forms_ with which assets are exchanged, where a form is any combination of format, schema, and semantics that allows consumers to process the content.

> XML, JSON, and CSV are asset types because you can process their content under a very general semantics; XML and JSON are self-describing in this respect, while CSV requires associated metadata (delimiter, encoding, quoting, header, etc.). Codelists in SDMX-ML identify also an asset type, now with more specific semantics. So do codelists in CSV, even though the metadata already required for CSV assets now must be extended to mark the column that contains code. Codelists, on the other hand, do _not_  identify an asset type as we don't know how to process them, the type is too abstract for our purposes.

* **asset APIs** are Java APIS for the content of assets.  Assets of a given type are associated with one or more APIs.

 > asset types, asset APIs, and repository APIs, can be widely supported, globally or within certain domains. We say that they are _standard_ (de jure or de facto). The first key idea of the `virtual-repository` is that clients and repository that exchange assets of standard types do not need to know each other.

 > ingestion and dissemination reflect the POV repositories. Clients however _publish_ and _import_ assets. A key idea of the `virtual-repository ` is that the types with which assets are published (imported) by clients do _not_ have to be the same types with which the _same_ assets are ingested (disseminated) by repositories. Intermediaries between clients and repositories can convert between types.


Check out the [[domain objects|Domain Objects]] that model these concepts in code.