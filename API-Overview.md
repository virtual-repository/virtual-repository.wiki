**(in progress)**

If the domain concepts are clear, let's see how they shape up in the API of the `virtual-repository`. 

Here the story splits in three parts, because the `virtual-repository` has different types of _clients_. Each type brings its own angle over things, interacting with the `virtual-repository` in different ways and for different purposes. As a result, some elements of the API are shared by all clients, others are just for some clients.

- **applications** use the `virtual-repository` to discover, import, or publish assets from and to a set of underlying repositories. Typically, applications act on behalf of end-users.

 > a codelist management application, `refman`, uses the `virtual-repository` to present its users with codelists available in a number of remote repositories. It then uses the `virtual-repository` to retrieve the content of codelists which users wish to import. Finally, `refman` uses the `virtual-repository` again to publish selected codelists in selected repositories, again on users' request.

- **plugins** augment the `virtual-repository` with support for specific repositories. Through plugins, the requests of applications are translated and addressed to those repositories.

 > a plugin accesses a local master database, `refstore`, and makes the codelists therein available to applications like `refman` above. Another plugin, `refeg`, does the same for one or more remote SDMX Registries. `refman` works with both CSV and SDMX, so deploys both plugins alongside the `virtual-repository` to "reach" database and registries.

- **extensions** augment the `virtual-repository` with support for specific asset types. They bring along the interfaces and implementations that allow applications and plugins to exchange assets of those types.

 > an extension `tabular-ext` defines the type of CSV assets, including codelists, and the content APIs through which they can be made available. Another extension, `sdmx-ext`, does the same for SDMX assets. `refman`, `refstore`, and `refreg` all use `tabular-ext` and `sex-ext`.

Applications are the primary clients of the `virtual-repository `. Plugins and extensions exist to make it _modular_ with respect to repositories and asset types.

 > The part of the API that faces plugins and applications is more specifically a *Service Provider Interface (SPI)*.