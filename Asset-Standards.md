The `virtual-repository` mediates exchange of data assets between clients and repositories in standard formats. By _standard_ we mean a data representation that:

* is appropriate to the semantics of the content of assets;
* is widely used in the domain in which clients and repositories operate;
* is therefore adequately served by tools. 

Standards can be defined as exchange or storage formats (e.g. CSV), data languages (e.g. XML, RDF, JSON, specific XML languages, specific RDF languages, etc), language APIs (e.g. DOM for unconstrained XML), or abstract data models. The boundaries between categories are blurred, and we have nothing to gain from drawing them arbitrarily.

We discuss here how `virtual-repository` represents standards, both in terms of metadata and content. In the process, we discuss the design rationale behind some of our [[domain objects|Domain Objects]]. Make sure you have given at least a look at our [[domain concepts|Domain Concepts]] first. 

Scroll down for a list of supported standards.

# Representing Standards

* a standard maps onto an `Asset` implementation. More precisely, any such implementation _describes_ assets available in that standard. We deal with content separately (see below).

* `virtual-repository` predefines `Asset` implementations for known standards. Plugins that support a given standard for a given `RepositoryService` _must_ create or consume instances of the corresponding `Asset` implementation. For example, `virtual-repository` defines a `CsvAsset` class to describe assets available in the CSV format. All plugins that support CSV must create or consume `CsvAsset` instances;

* but most standards can represents assets with very different semantics. For example, CSV may represent a broad range of semantics and, depending on their `RepositoryService`, individual plugins may be able to discover, retrieve and publish both CSV assets that represent code lists and CSV assets that represent terminologies. Thus `CsvAsset` is too broad a type for a client that uses those plugins only for codelists. We then make `CsvAsset` abstract, and subclass it as per the semantics of the assets, e.g. with a `CsvCodelist` subclass. 

* an `Asset` implementation _must_ describe all the properties required to consume an asset which is made available in the corresponding standard. These are the properties that a) the standard does not predefine, i.e. may vary across assets, and b) are not described within the content of individual assets. For example, the `CsvAsset` class must describe encoding, delimiter character, quoting character, the existence of a header row, and the sequence of column names;

* an Asset implementation _may_ also describe additional properties in order to preserve information that would be otherwise lost in that standard. For example, the `CsvAsset` class describes the name of columns as `QName`s, rather than plain strings, thus preserving namespace URIs when these are available. Similarly, `CsvAsset` describes the _type_ of each column, again as a `QName`. Consumers of `CsvAsset` instance may or may not make use of this additional information;
  
# Modelling Standard Content

* the content of an asset which is made available in a given standard can be presented with a number of different APIs. Plugins that supports a given standard _must_ support at least one such API. 

* clients may also support multiple APIs for a given standard. At first sight this seems a good service to offer. However, each API pours in principle extra dependencies on the classpath of the client, including indirect dependencies that may be general-purpose hence more prone to clash with client choices (e.g. XML parsers). This may be problematic whenever these dependencies remain unused by clients, or when they force clients to use given version. (Of course, the problem exists because we assume conventional, non-modular deployment environments. OSGi containers would not suffer from it, but OSGi containers are not target environments for us).  

* For these reasons, it is wiser to limit API support to APIs that _a)_ are expected to be of common usage, _b)_ are usable by clients only at some effort. These are the so-called _base APIs_, and we expect plugins that support the CSV standard to adopt them. 

* Base APIs are established _by convention_, in that there is no mechanism within `virtual-repository` that forces base APIs, even when it embeds . For each standard, we identify base APIs and endeavour to make them supported by plugins. Thus we identify `InputStream` and `Tabular` as base APIs for CSV assets.


* For example, a base APIs for CSV assets may be an `InputStream` of characters, which leaves clients entirely free to choose how to parse the data. `virtual-repository` includes also a second base API for CSV assets, `Tabular`, which provides a structured view of any form of tabular data. `Tabular` is justified by the following observations: _a)_ we expect most client to need structure-based access, and _b)_ we know that parsing `InputStream`s to build a structure view is tedious and error prone. Combining _a)_ and _b)_, we conclude that `Tabular` is a useful service for the vast majority of clients. Of course, `Tabular` has the cost of introducing a dependency on `open-csv` 3rd party library on the client's classpath. In this occasion, the compromise seems warranted.

* we define the transformation `InputStream`<->`Tabular` in `virtual-repository` itself, so that all plugins can share it and easily derive support from one base API to the other. 

* plugins will rarely use base APIs to pull or push asset content over the network. These are _dissemination APIs_ and _ingestion APIs_ that we will typically be repository-specific. For example, the dissemination/ingestion API of plugins for RDBMS-based repository services (e.g. RTMS) may be JDBC-based, or they may be based on custom object models supported by repository-specific client libraries used by the plugins (e.g. as for RTMS client APIs). We cannot avoid the dependency problem for ingestion and dissemination APIs.

# Supported Standards

## CSV

* abstract implementation: `CsvAsset`;
* concrete implementation: `CsvCodelist` (type:`CsvCodelist.type`); 
* base APIs: `InputStream`, `Table`;

## SDMX

* abstract implementation: `SdmxAsset`;
* concrete implementation: `SdmxCodelist`, (type:`SdmxCodelist.type`); 
* base APIs: `InputStream`, `SdmxBeans`;