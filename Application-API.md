
Applications are the primary [clients](Applications, Plugins, and Extensions) of the `virtual-repository`. So we are going to pick an imaginary one to show what it takes to use the `virtual-repository`:

 > `Listman` is an interactive codelist management app with excellent I/O facilities. Users can upload their own codelists, but also start from codelists stored in remote repositories. In particular they can browse the available codelists and select those they wish to import. Users can also publish the codelists they've created or modified. They can browse all the available repositories and select those they wish to target.`

Essentially, `Listman` implements codelist discovery, import, and publication on top of the `virtual-repository`.  Let's see how `Listman`:

* sets up its [dependencies](Application Dependencies).
* [initialises](Initialisation) the `virtual-repository`;
* [discovers](Asset Discovery) assets of interests;
* [retrieves](Asset Retrieval) their content;
* [publishes](Asset Publication) their content.

