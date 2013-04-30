The `virtual-repository` promotes loose coupling by mediating exchange of data assets between clients and repositories in standard formats. By _standard_ we mean a data representation that:

* is appropriate to the semantics of the content of assets;
* is widely used in the application domain in which clients and repositories operate;
* is therefore adequately served by tools. 

Standards can be defined as exchange or storage formats (e.g. CSV), data languages (e.g. XML, RDF, JSON, specific XML languages, specific RDF languages, etc), language APIs (e.g. DOM for unconstrained XML), or abstract data models. The boundaries between categories are blurred, of course, and we have nothing to gain from arbitrary drawing them.

# Representing Standards

* we model assets as `Asset` implementations. Specifically, any such implementation describes assets available in a given standard. 

* to decouple clients and repositories, `virtual-repository` predefines `Asset` implementations for known standards. Plugins that support a given standard for a given `RepositoryService` must create or consume instances of the corresponding class. For example, `virtual-repository` defines a `CSV` class to describe assets available in the CSV format. All plugins that support CSV create or consume `CSV` instances;

* an `Asset` class must describe all the properties required to consume an asset which is made available in the corresponding standard. These are the properties that a) the standard does not predefine, i.e. may vary across assets, and b) are not described within the content of individual assets. For example, the CSV class must describe encoding, delimiter character, quoting character, the existence of a header row, and the sequence of column names;

**note**: some of the content APIs for that format may already describe this information. For example a custom CSV API may expose the properties listed above. In this case, we tolerate this redundancy because the client may choose a less self-describing API;

* an Asset implementation _may_ also describe additional properties in order to preserve information that would be otherwise lost in that standard. For example, the `CSV` class describes the name of columns as `QName`s, rather than plain strings, thus preserving namespace URIs when these are available. Similarly, `CSV` describes the _type_ of each column, again as a `QName`. Consumers of `CSV` instance may or may not make use of this additional information;
  

# Modelling Standard Content

* the content of an asset which is made available in a given standard can still be presented with a number of different APIs. 

* a plugin that supports a given standard must support at least one such API. For each standard, we then identify an API that all plugins that support that standard should support, the so-called _base API_. For example, the base API for CSV asset may be an `InputStream` of characters. 

* Plugins may and typically will pull or push asset content over the network under _dissemination APIs_ and _ingestion API_, respectively. For example, the dissemination/ingestion API of plugins for RDBMS-based repository services (e.g. RTMS) may be JDBC-based, or they may be based on custom object models supported by repository-specific client libraries used by the plugins (e.g. as for RTMS client APIs). 

* clients may support _additional APIs_ for a given standard. However, additional APIs place in principle additional dependencies on the classpath of the client. This may be problematic whenever these dependencies are not to be used by clients, or used in the same version. Accordingly, plugins should support additional APIs if doing so offers significant transparencies to potential clients of those APIs. For example, supporting a 3rd party API for CSV data such as `open-csv` is unlikely to offer such transparencies, as clients may easily feed the `InputStream` base API to the 3rd party API. 