
Main components:

* a `VirtualRepository` delegates its operations to a set of `Repository`s.
* a `Repository` takes responsibility for interactions with an actual repository. 
* a `Repository` is _relevant_ to the client if it disseminates/accepts `AssetType`s supported by the client.
* `Repository`s are managed by a dedicated `Repositories` class.
* The implementation of `VirtualRepository` is instantiated with a `Repositories` instance:

```
Repositories repos = …
VirtualRepository repo = new VirtualRepositoryImpl(repos);
```

#  The `Repositories` class

* `Repositories` can discover `Repository`s on the classpath.

    * thus a relevant `Repository` can be added  without recompiling the client. The client _may_ require a restart. 
    * where a restart can be avoided, `Repositories`' allows clients to search the classpath at runtime. 



* `Repositories` can also be configured in code. 

    * This simplifies testing and _may_ support dynamic configuration scenarios currently unforeseen.