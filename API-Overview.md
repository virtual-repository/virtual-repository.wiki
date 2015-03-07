(In progress)

The `virtual-repository` interfaces three classes of clients:

- **repository clients** use the `virtual-repository` to discover, retrieve, or publish assets from and to repositories.

 > a repository client use the `virtual-repository` to discover and then selectively retrieve CSV codelists from a set of repositories. Another uses it to publish a given codelist into a SDMX registry.

- **plugins** augment the `virtual-repository` with support for specific repositories.

 > a plugin accesses a legacy reference database and makes its codelists available in CSV. Another discovers, reads, and writes codelists from and to a set of SDMX Registries. 

- **extensions** augment the `virtual-repository` with support for specific asset types and their content APIs.

 > an extension defines the type of CSV assets, including codelists, and the content APIs through which they can be made available. Another  extension does the same for SDMX assets.