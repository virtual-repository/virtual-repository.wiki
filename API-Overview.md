(In progress)

If the domain concepts are clear, let's see how they are captured in the API of the `virtual-repository`. 

Here the story splits in three parts, as the `virtual-repository` has different types of clients, each of which brings its own angle over concepts:

- **applications** use the `virtual-repository` to discover, retrieve, or publish assets from and to a set of underlying repositories. Applications are the primary clients, of course, and typically act on behalf of end-users.

 > a codelist management application uses the `virtual-repository` to discover external codelists from a number of remote repositories. It then presents them to users through some kind of interactive interface, and uses the `virtual-repository` again to retrieve the content of codelists which users have selected for import. Finally, the application uses the `virtual-repository` to publish given codelists in given repositories, again on user's request.

- **plugins** augment the `virtual-repository` with support for specific repositories. Through plugins, the requests of repository clients can be met against those repositories.

 > a plugin accesses a legacy reference database and makes its codelists available in CSV. Another plugin discovers, reads, and writes codelists from and to a set of SDMX Registries. 

- **extensions** augment the `virtual-repository` with support for specific asset types. Through extensions, repository clients and plugins acquire the APIs 

 > an extension defines the type of CSV assets, including codelists, and the content APIs through which they can be made available. Another  extension does the same for SDMX assets.

Plugins and extensions make the `virtual-repository` _modular_ with respect to repositories and asset types. Clients configure 