A good way to get into the API of the `virtual-repository` is to understand first who's meant to use it. 

> make sure you're already familiar with the [domain concepts](Domain Concepts).

As it turns out, the `virtual-repository` has three types of _clients_. Different clients come from different perspectives and interact with the API in different ways. This means that, while some bits of the API are shared by *all* clients, others are just for *some* clients.

Here are the clients:

- **applications** use the `virtual-repository` to discover, import, or publish assets from and to a set of underlying repositories, typically on behalf of users.

 > `ref-man` is a hypothetical codelist management application that uses the `virtual-repository` to present users with the codelists available in a number of relevant repositories. It then uses the `virtual-repository` to retrieve the content of codelists which users wish to import. And it also uses the `virtual-repository` to publish selected codelists in selected repositories, again when users say so.



- **plugins** augment the `virtual-repository` with support for specific repositories. They essentially mediate between the requests of applications and those of specific repositories.

 > `virtual-acme` is a hypothetical plugin for a local database of master data. It makes the codelists available in it to applications like `ref-man` above. `virtual-sdmx` is another plugin that does the same for any SDMX Registry it is configured to access. `ref-man` can work with CSV codelists and SDMX codelists, so it gets deployed with `virtual-acme` and `virtual-sdmx` to "reach" both the database and the registries.

- **extensions** augment the `virtual-repository` with support for specific asset types. They bring along the interfaces, classes, constants, etc. that applications and plugins need in order to exchange assets of those types.

 > `tabular-ext` is a hypothetical extension that adds support for CSV assets, including codelists. `sdmx-ext` is another does the same for SDMX assets. `virtual-acme` uses `tabular-ext`, `virtual-sdmx` sdmx-ext`, and `ref-man` uses both.

Note now:

* applications are the primary clients of the `virtual-repository`, plugins and extensions exist just to make it _modular_.

  > the part of the `virtual-repository` API that interfaces plugins and applications is technically a *Service Provider Interface (SPI)*.

* applications have no dependencies on plugins. They only depend on the API of the `virtual-repository`, and on one or more extensions. Likewise, plugins do not "know" applications, only the SPI of the `virtual-repository` and the API of one or more extensions. Extensions implement the SPI of the `virtual-repository` and "know" neither applications or plugins. Finally, the `virtual-repository` "knows" no client, but provides the "place" where all clients eventually meet.