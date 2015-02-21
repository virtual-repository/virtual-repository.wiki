As far as the `virtual-repository` is concerned, the world contains the following things:

* **repositories** are services that _ingest_ and/or _disseminate_ data assets via dedicated APIs, typically over private or public networks.

 > a corporate database, a public data gateway, an Sdmx Registry, and an FTP server are representative examples of different classes of repositories. The database may be private and use JDBC as its API. The gateway may be public and expose a custom Rest API. The Registry uses a standard API in statistical domains. The server's API is a global standard.

* **assets** are datasets held in repositories. Anything worth exchanging is an asset. Assets have _metadata_ that describes them, and actual _content_ of course.

 > a codelist, a vocabulary, a set of geographical features, a a time series, and a document are all examples of assets. A single code, term, feature, observation, or string are _not_. Assets are for _coarse-grain_ exchange, and the `virtual-repository` is not for fine-grain querying.

* **asset types** are the _forms_ with which assets are exchanged, where a form is any combination of format, schema, and semantics that allows consumers to process the content.

 > XML, JSON, and CSV are types with very general semantics (some would say none). XML and JSON are self-describing, CSV requires companion metadata (delimiter, encoding, quoting, header, etc.). We can also speak of the type of codelists in SDMX-ML, introducing a little more semantics. We can say the same for codelists in CSV, provided the metadata required for CSV assets marks also the column that contains codes. We _cannot_ speak of the asset type of codelists, however, because knowing a dataset is a codelist does not give us any clue as to how we can process it.

* **asset APIs** are Java APIs for the content of assets. 

 > `InputStream`, `InputSource', `JsonTree`, `CodelistBean`, and `Table` are all examples of asset APIs. `InputStream` is an API for any asset, `InputSource' for any XML asset, `JsonTree` for any JSON asset, `CodelistBean` for any codelist in SDMX, Table for any CSV asset. `InoutStream` and `InputSource` are generic APIs of the Java platform. `JsonTree` is generic from a well-known third-party library. `CodelistBean` is codelist-specific from a lesser-known library. `Table` is generic from the `virtual-repository` itself.

Some additional notes:



 For any given asset type there can be of a given type are associated with one or more APIs.

 > 


* asset types, asset APIs, and repository APIs, can be widely supported, globally or within certain domains. We say that they are _standard_ (de jure or de facto). The first key idea of the `virtual-repository` is that clients and repository that exchange assets of standard types under standard asset APIs do not need to know each other; the `virtual-repository` can broker the exchange for the convenience of both parties. 

* ingestion and dissemination reflect the POV repositories. Clients however _publish_ and _import_ assets. A key idea of the `virtual-repository ` is that the types with which assets are published (imported) by clients do _not_ have to be the same types with which the _same_ assets are ingested (disseminated) by repositories. Intermediaries between clients and repositories can convert between types.


Check out the [[domain objects|Domain Objects]] that model these concepts in code.