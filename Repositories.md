Main components:

* a `VirtualRepository` delegates its operations to a set of `Repository`s.
* a `Repository` takes responsibility for interactions with an actual repository. 
* a `Repository` is _relevant_ to the client if it disseminates/accepts `AssetType`s supported by the client.
* `Repository`s are managed by a dedicated `Repositories` class.

#  The `Repositories` class

`Repository`s can be loaded from the classpath.

* the standard `ServiceLoader` mechanism can be used for classpath discovery.
* clients can add a relevant `Repository` without recompilation, only a restart/reload.  
 
`Repository`s can also be explicitly added. 
* this supports testing and _may_ support dynamic configuration scenarios (currently unforeseen).


Whether loaded or added, `Repository`s must be uniquely named.
* `Repository` with the same name of previously loaded/added `Repository` will not be loaded/added.

`Repository`s can be looked up by name.
* to promote uniqueness, `Repository` names are `Qname`s.

`Repository`s can be listed.

`Repository`s can be listed by `AssetType`.
* all those that can produce assets of a given type.
* all those that can accept assets of a given type.