A good way to get into the API of the `virtual-repository` is to understand who's meant to use it. 

> make sure you've already had a look at the [domain concepts](Domain Concepts).

As it turns out, the `virtual-repository` has three types of clients: 

- **applications** use the `virtual-repository` to discover, import, or publish assets from and to a set of underlying repositories, typically on behalf of users.

 > take `list-man`, a hypothetical codelist management application. `list-man` uses the `virtual-repository` to show its users all the codelists that are available in a number of external repositories. It then uses the `virtual-repository` to retrieve the content of codelists which users wish to import. And it also uses the `virtual-repository` to publish selected codelists in selected repositories, again when users say so.

- **plugins** augment the `virtual-repository` with support for specific repositories. They translate the requests of applications for those repositories, and vice-versa adapt the responses of the repositories to those expectations by the applications.

 > `virtual-acme` is a hypothetical plugin for a local database of master data. It makes the codelists in the database available to applications like `list-man` above. `virtual-registry` is another plugin that does the same for any SDMX Registry mentioned in its configuration. `list-man` can work with CSV codelists and SDMX codelists, so it relies on `virtual-acme` and `virtual-sdmx` to tap into both local database and remote registries.

- **extensions** augment the `virtual-repository` with support for specific asset types. They bring along the interfaces, classes, constants, etc. that applications and plugins need in order to exchange assets of those types. 

 > `csv-ext` is a hypothetical extension that adds support for CSV assets, including codelists. `sdmx-ext` is another does the same for SDMX assets. `virtual-acme` relies on `csv-ext` to speak of CSV codelists and their content APIs. Similarly, `virtual-registry` relies on `sdmx-ext` to speak of SDMX codelists and their content APIs. Since `list-man` works with both CSV codelists and SDMX codelists, it relies on both extensions.

Applications are primary clients for the `virtual-repository`. Plugins and extensions exist instead to make it _modular_:  applications need only be concerned with extensions and plugins that deal with relevant asset types and repositories. 

 > Modularity reduces the footprint of application deployments. It avoids crowded and clash-prone runtimes. 

Note also that applications have no source dependencies on plugins, they are just co-deployed. 

  > `list-man` can be deployed with any plugin that supports CSV or SDMX codelists, in addition to or in replacement of `virtual-acme` and `virtual-registry`. Plugins are "dropped" in application runtimes.

  > In Maven terms, plugins are application dependencies with `runtime` scope.

The `virtual-repository` is ultimately the "place" where all the clients meet. While some parts of its API are shared by *all* clients, others are just for *some* clients. 

If you [write applications](Application API), there is only a subset of the API you need to look into. If you [write extensions]((Extension API)) or [plugins](Plugin API), the relevant subsets are others.