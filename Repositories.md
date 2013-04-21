`Repositories` is a manager of `Repositories`.

* it is used by the `VirtualRepository` to obtain `Repositories`.
* it _may_ be used by clients to configure the `VirtualRepository`.

It can load `Repository`s from the classpath.

* the standard `ServiceLoader` mechanism can be used for classpath discovery.
* clients can add a `Repository` without recompilation, only a restart/reload.  
 
It can can take `Repository`s from clients. 

* this supports testing and _may_ support dynamic configuration scenarios (currently unforeseen).

It requires `Repository`s to be uniquely named.

* won't load/add a `Repository` with an existing name.

It can return all loaded/added `Repository`s.

It can return `Repository`s by name.