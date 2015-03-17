After setting up its [dependencies](Application Dependencies), [Listman](Application API) is ready to work with the `virtual-repository`. 

Somewhere in its sources, `Listman` creates a `VirtualRepository` instance:

```java
import static ....VR.*;
...
VirtualRepository repo = repository();
```

 > `VirtualRepository` is an interface, you can mock it at will to drive its tests.

At this point, the `virtual-repository` scans the classpath for [plugins](Applications, Plugins, and Extensions). Based on `Listman`'s dependencies, it finds `virtual-acme` and `virtual-registry`. It validates them, initialises them and makes them ready for later use. 

This is also the time when plugins provide one or more repositories to the `virtual-repository`. `virtual-acme` plugs in a single repository, `virtual-registry` plugs in as many repositories as it finds specified in its configuration.

> **Q: Can I inspect the repositories that have been plugged in?**

>**A:** you can, and you will have to when it comes to [publishing assets](Asset Publication) . Just do:

> ```java
 Repositories repositories = repo.repositories(); 
 ```
 
>  `Repositories` is an `Iterable<Repository>` and has all sorts of facilities to lookup or find those you might need (e.g. by supported [asset types and content APIs](Domain Concepts). The individual `Repository` instances are named and can carry quite some info in open-ended key-valued properties . And you can even add new properties as (temporary) "application markers", if you want.

> `Listman` shows this info in a number of places, e.g. to illustrate the provenance of  assets available for import and to compile a list of repositories that the users can indicate as [publication targets](Asset Publication).

>-----------

> **Q: Can I add or remove repositories at runtime?**

> **A:**  yes, `Repositories`  is mutable, you can add  or remove one or more`Repository` instances from and to it at any time.  When would you want to do that? For example:

> * `Listman` takes the address of additional SDMX Registries from their users and then ask the `virtual-registry` plugin to create such instance. 

>* `Listman` also takes hints from their users and exclude, permanently or temporarily, some SDMX Registries.  

> There are also other factory methods that start with known repositories, rather than those found scanning the classpath: 

> ```java
Repository repo1,repo2, ... ;
...
VirtualRepository virtualrepo = repositoryWith(repo1,repo2,...);
```

> These are of course advanced application scenarios, though not that far-fetched. 

>-------------

> **Q: Can I add plugins at runtime?**

> **A:**  you can rescan the classpath for new plugins at any time. Just do:

> ```java
repo.repositories().load();
```

>  `Listman` might allows admin users to upload new plugins through a management interface. It then makes them available on the classpat through dedicated class loaders, and then asks for a rescan. 

> Of course this another advanced scenario.

Then `Listman`propagates the `VirtualRepository` instance throughout its sources, as a singleton, so that it's available wherever it's needed.

 > Let's pretend `Listman` uses Context and Dependency Injection (CDI) for this. Your app may do the same, or use some other DI approach (e.g. Spring, Guice, Dagger, etc). Alternatively, it may rely on a factory class or some static factory methods. This is pure application business, you know better. 