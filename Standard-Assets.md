The `virtual-repository` mediates exchange of data assets between clients and repositories in standard formats. By _standard_ we mean a data representation that:

* is appropriate to the semantics of the assets;
* is widely used in the domain in which clients and repositories operate;
* is adequately served by tools (e.g. parsers, converters, etc). 

Standards can be defined as formats (e.g. CSV), data languages (e.g. XML, RDF, JSON, XML languages, RDF languages, etc), language APIs, or abstract data models. Boundaries between categories are often blurred, and we have nothing to gain from drawing them arbitrarily.

We discuss here how we represent standards in `virtual-repository`, both in terms of asset metadata and asset content. In the process, we discuss the design rationale behind some of our [[domain objects|Domain Objects]]. So make sure you have already given a look at our [[domain concepts|Domain Concepts]]. 

If instead you want to know what standards we support, scroll down.

# Representing Standards

* we map standards onto implementations of the `Asset` interface. More precisely, any such implementation _describes_ assets available in a given standard. We deal with the content of assets separately (see below).

* we predefine `Asset` implementations for the standards we support. Plugins that support a given standard _must_ create or consume instances of the corresponding `Asset` implementation. For example, we define a `CsvAsset` class to describe assets available in the CSV format. All plugins that support CSV must create or consume `CsvAsset` instances;

* what kind of description do `Asset` implementation provide? They describe properties required to consume an asset available in the corresponding standard. These are the properties that a) the standard does not predefine, i.e. may vary across assets, and b) are not described within the content of individual assets. For example, the `CsvAsset` class describes the encoding, delimiter character, quoting character, the existence of a header row, the sequence of column names, etc;

* `Asset` implementations may also describe additional properties that preserve information that would be otherwise lost in that standard. For example, the `CsvAsset` class describes the name of columns as `QName`s, rather than plain strings, thus preserving namespace URIs when these are available. Similarly, `CsvAsset` describes the _type_ of each column, again as a `QName`. Consumers of `CsvAsset` instance may or may not make use of this additional information;

* we recognise that most standards can represents assets with very different semantics, e.g. CSV. For example, a plugin may discover, retrieve and publish, code lists as well as terminologies as CSV assets. A client that wishes to use the plugin only for codelists finds that the `CsvAsset` class is too broad to characterise what it wants. When it discovers CSV assets here may get back data it does not expect and in fact is not interested in. For this reason, we make `CsvAsset` abstract, and subclass it along the semantics of assets, e.g. with a `CsvCodelist` subclass. Now the client can use the plugin and be precise in its requirements.

* since 'Asset' classes map to standards, we can use reflection or the `instanceof` operator to recognise the standard in which `Asset` objects are available. However, we prefer a more explicit approach and dedicate the `AssetType` interface to represent standards. All `Asset` objects have an associated `AssetType` object which indicates the standard in which the assets are available. `AssetType`s describe standards (e.g. their name or a version), as much as `Asset`s describe assets available in those standards. Some `AssetType` implementations are singleton classes, i.e. all `Asset`s available in the same standard share the same `AssetType` object. For example, the `CsvCodelist` class defines a constant for the type of its instances, `CsvCodelist.type`, and all `CsvCodelist`s share the value of that constant.
  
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