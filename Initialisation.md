After setting up its [dependencies](Application Dependencies), `Listman`, is ready to work with the `virtual-repository`. Somewhere in its sources, it creates a `VirtualRepository` instance:

```java
static import ....VR.*;
...
VirtualRepository repo = repository();
```

 > **note:** `VirtualRepository` is an interface and `Listman` can mock it at will to drive its tests.

At this point, the `virtual-repository` scans the classpath for [plugins](Applications, Plugins, and Extensions). Based on `Listman`'s dependencies, it finds, among others, `virtual-acme` and `virtual-registry`. It validates them, initialises them and makes them ready for later use. 

Plugins contribute with one or more `Repository`s. `virtual-acme` contributes a single repository, `virtual-registry` contributes as many repositories as it finds specified in its configuration.

Having created the `VirtualRepository` instance, `Listman` can propagate it throughout its sources, as a singleton, so that it's available wherever it's needed.

 > 'Listman` may use Context and Dependency Injection (CDI) for this, or some other DI approach (e.g. Spring, Guice, Dagger, etc). Alternatively, it may rely on a factory class or some static factory methods. This is pure application business. 