A good way to get into the API of the `virtual-repository` is to understand *who it's meant for*. 

> make sure you're already familiar with the [domain concepts](Domain-Concepts).

As it turns out, the `virtual-repository` has three types of _clients_. Different clients come from different perspectives and interact with the API in different ways. This means that, while some bits of the API are shared by *all* clients, others are just for *some* clients.

Here are the clients:

- **applications** use the `virtual-repository` to discover, import, or publish assets from and to a set of underlying repositories, typically on behalf of users.

 > a codelist management application, say`ref-man`, uses the `virtual-repository` to present its users with the codelists available in a number of remote repositories. It then uses the `virtual-repository` to retrieve the content of codelists which users wish to import. It also uses the `virtual-repository` to publish selected codelists in selected repositories, again when users say so.

- **plugins** augment the `virtual-repository` with support for specific repositories. They mediate between the requests of applications and those repositories.

 > a plugin accesses a local master database, and makes the codelists available in it to applications like `ref-man` above. Another plugin does the same for one or more remote SDMX Registries. `ref-man` works with both CSV and SDMX, so its authors deploy both plugins to "reach" database and registries.

- **extensions** augment the `virtual-repository` with support for specific asset types. They bring along the API elements (interfaces, classes, constants, etc) that applications and plugins need in order to exchange assets of those types.

 > an extension, defines the type of CSV assets, including codelists, and the content APIs through which they can be made available to applications and plugging. Another extension does the same for SDMX assets. `reman` and the two plugins above use both extensions.

Note what follows:

* applications are the primary clients of the `virtual-repository `, plugins and extensions exist to make it _modular_.

  > The part of the `virtual-repository` API that faces plugins and applications is technically a *Service Provider Interface (SPI)*.

* applications and plugins depend on the API of the `virtual-repository` and its extensions. Plugins implement the SPI of the `virtual-repository` and the API of its extensions. They do not know each other. 