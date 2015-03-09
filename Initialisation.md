Somewhere in its sources, `Listman` creates a `VirtualRepository` instance:

```java
static import ....VR.*;
...
VirtualRepository repo = repository();
```

 > `VirtualRepository` is an interface and `Listman` can mock it at will to drive its tests.

`Listman` propagates this instance in all sources that need to interact with it.

 > for this, 'Listman` uses Context and Dependency Injection (CDI). Other applications may use other DI approaches (e.g. Spring, Guice, Dagger, etc), or else rely on some factory.

At this point, the `VirtualRepository` instance scans the classpath for the available plugins and finds, among others, `virtual-acme` and `virtual-registry`. It validates them, initialises them and makes them ready for later use. 

Plugin contribute with one or more `Repository`s. `virtual-acme` contributes a single repository, `virtual-registry` contributes as many repositories as specified in its configuration.

 > `virtual-registry` is fictional and its configuration is irrelevant here. Typically, plugins look for files in well-documented locations when they're first initialised by the `virtual-repository`. 