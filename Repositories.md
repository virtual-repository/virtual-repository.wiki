Main components:

* a `VirtualRepository` delegates its operations to a set of `Repository`s.
* a `Repository` takes responsibility for interactions with an actual repository. 
* a `Repository` is _relevant_ to the client if it disseminates/accepts `AssetType`s supported by the client.
* `Repository`s are managed by a dedicated `Repositories` class.

#  The `Repositories` class

* `Repositories` can discover `Repository`s available in the classpath.
    - The standard `ServiceLoader` mechanism can be used for classpath discovery.
    - clients can add a relevant `Repository` without recompilation, only a restart/reload. 

* `Repositories` can also be configured in code. 

    * this supports testing and _may_ support dynamic configuration scenarios (currently unforeseen).