A good way to get into the API of the `virtual-repository` is to understand who's meant to use it. 

> make sure you've already had a look at the [domain concepts](Domain Concepts).

As it turns out, the `virtual-repository` has three types of clients. Some parts of the API are shared by *all* clients, others are just for *some* clients.

- **applications** use the `virtual-repository` to discover, import, or publish assets from and to a set of underlying repositories, typically on behalf of users.

 > take `list-man`, a hypothetical codelist management application. `list-man` uses the `virtual-repository` to show its users all the codelists that are available in a number of external repositories. It then uses the `virtual-repository` to retrieve the content of codelists which users wish to import. And it also uses the `virtual-repository` to publish selected codelists in selected repositories, again when users say so.



- **plugins** augment the `virtual-repository` with support for specific repositories. They translate the requests of applications for those repositories, and vice-versa adapt the responses of the repositories to those expectations by the applications.

 > `virtual-acme` is a hypothetical plugin for a local database of master data. It makes the codelists in the database available to applications like `list-man` above. `virtual-registry` is another plugin that does the same for any SDMX Registry mentioned in its configuration.

- **extensions** augment the `virtual-repository` with support for specific asset types. They bring along the interfaces, classes, constants, etc. that applications and plugins need in order to exchange assets of those types. `list-man` can work with CSV codelists and SDMX codelists, so it gets deployed with `virtual-acme` and `virtual-sdmx` to "reach" both the database and the registries.

 > `tabular-ext` is a hypothetical extension that adds support for CSV assets, including codelists. `sdmx-ext` is another does the same for SDMX assets. `virtual-acme` uses `tabular-ext`, `virtual-registry` uses `sdmx-ext`, and `list-man` uses both.

Note now:

* applications are the primary clients of the `virtual-repository`, plugins and extensions exist just to make it _modular_.

  > the part of the `virtual-repository` API that interfaces plugins and applications is technically a *Service Provider Interface (SPI)*.

* applications have no source dependencies on plugins. Vice versa, plugins do not "know" applications. 

  > `list-man` can be deployed with any plugin that supports CSV or SDMX codelists, in addition to or in replacement of `virtual-acme` and `virtual-registry`. Likewise, `virtual-acme` and `virtual-registry` can be deployed alongside any other application that works with CSV or SDMX assets.

* applications and plugins depend on extensions, but extensions "know" neither applications or plugins. 


* the `virtual-repository` "knows" none of its clients, but provides the "place" where they can all meet.