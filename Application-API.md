
Applications are the primary [clients](Applications, Plugins, and Extensions) of the `virtual-repository`. Let's pick an imaginary one:

 > `Listman` is an interactive codelist management app with good I/O facilities. Not only can users can upload their own codelists, they can also get codelists stored in remote repositories. In particular, they can browse the available codelists and select those they wish to import. They can also publish the codelists they've created or modified. For this, they browse all the available repositories and select those they wish to target.`

Essentially, our `Listman` implements codelist discovery, import, and publication on top of the `virtual-repository`.  Let's see how the application:

* sets up its [dependencies](Application Dependencies).
* [initialises](Initialisation) the `virtual-repository`;
* [discovers](Asset Discovery) assets of interests;
* [retrieves](Asset Retrieval) their content;
* [publishes](Asset Publication) their content.

