The `virtual-repository` maps its [[domain concepts|Domain Concepts]] onto the following language types:

* `VirtualRepository`s have `RepositoryServices` and can: _a)_ discover `Assets` of given `AssetType`s across `RepositoryService`s, _b)_ return the content of discovered `Assets` from the corresponding `RepositoryService`, and _c)_ publish an `Asset`s content to a given `RepositoryService`.

* `Asset`s have a unique identifier, a name, an `AssetType`, a origin/target `Repository`, and optional `Properties`;

* `AssetTypes` have a name;

* `Repositories`s are mutable collections of `RepositoryServices`s, which they can discover;

* `RepositoryServices`s have a qualified name, optional `Properties`, a `Browser`, optional `Reader`s, and optional `Writer`s (but at least one between `Reader`s and `Writer`s);

* `Browser`s are bound to a `RepositoryService` and discover `Asset`s of given `AssetType`s that are available through that service;

* `Reader`s are bound to a `RepositoryService` and retrieve under a given API the data of `Asset`s of a given `AssetType` which are available through that service;

* `Writer`s are bound to a `RepositoryService` and publish `Asset`s of a given `AssetType` through that service, expecting data under a given API;

* `Properties` are mutable collections of `Property`s. 

* `Property`s have a name, a value, and an optional description. 