# The Virtual Repository

There is a lot of data out there that may be fed to your application, and not all of it can reach it from that pretty "upload" button you show to your users. There are also lots of places out there which your app may feed back, now that you've changed, transformed, or enriched whatever data you could lay your hands on. 

Pity then that developing good _import_ and _publish_ features should take so much effort. Yes, there are a handful of protocols/formats in your domain that put some order in what you may expect to consume, or be expected to produce. And you're even prepared to map a few of these "standards" to and fro' your internal model of the data (after all, who else can do this but you?). 

But you still need to contend with a variety of _sources_ and _sinks_, each of which may require you to support one more standard or, worse, a custom data model (e.g. some XML or RDF language). You also need to find some way to paper over differences, and present your application and your users with a uniform view of what data can come in and what places it can travel to. 

The `virtual-repository` helps you build this view. It is a client library, just a mere Jar. So, target one or two key standards for import/publish, and prepare to map them to and from your own model. Then ask the Virtual Repository to discover all the data "in the hood" which is available in the standards you support. Let your users pick one, and ask the `virtual-repository` to give you its content in an API you want to work with. Do your mapping and be done. And when it comes to publish your data, ask the `virtual-repository` who "in the hood" may accept one of the standards you support. Let your users pick one of the possible sinks, then transform the data, and tell the `virtual-repository` to send it to the sink they've picked. 

Sure, there are lots of technical details underneath this picture, and we discuss them at length in our Wiki. But for now, stick with the broad picture and what it means for your users when you present it under shiny GUIs. Quite a step beyond your "upload" button! 

So who's in "the hood"? The `virtual-repository` finds out when your application starts up. It looks around the machine for other Jars that advertise some __repositories__, i.e. the sinks and sources that can give and/or take data in some standards. Inside these Jars there live __plugins__ that extend the `virtual-repository` to satisfy your requests. Each plugin knows how to discover, fetch, and publish data to and fro' some remote repository , either a specific repository (e.g. that pesky relational database in your institution) or any instance of a standard class (e.g. any SDMX Registry). And each plugin knows how to adapt data for its repository, i.e. convert its expectations to and fro' one of the standard you support. That's how the `virtual-repository` shields your app from knowing how to talk to the world outside, and from the full range of standards you'd otherwise need to work with.

Clearly the "hood" is empty without plugins, and the `virtual-repository` virtually useless. Bad news is that plugins don't write themselves. So who picks the bill? Repositories do. After all their mission is to _disseminate_ their assets to the masses. And if they do not make it easy to first provide and then consume these assets, who else should? Rest APIs is a way they may approach this problem. The `virtual-repository` is another, compatible way. And a much easier one at that, as the local APIs of plugins are way simpler to develop than remote APIs. And the extra bonus here is that plugins fit within a ready-made API for Java clients, the `virtual-repository` API. With a plugin, a repository service does not ask its Java clients to engage directly with Rest APIs.

This is all well and good, but it takes more than technical arguments to get the world outside your app to cooperate. Until a repository provides a plugin for you, we will on its behalf. We want to get the ball rolling by supporting enough connectivity to demonstrate the value of the `virtual-repository`. Where we do not reach, you can. What have you got to lose after all? You get a flexible, well-documented, and well-tested import/publish framework to guide your implementation. This means you fill small holes rather than architect from scratch, and that makes for far shorter dev cycles. Your app also avoids direct dependencies to repository services, including those legacy ones you'd really like to see phased out and yet have all the data you need just now . Mostly, what you produce is immediately reusable for your next app, or for your colleague's. As you implement functionality for you app, you are also building "capacity".

Want to know more? 

Check out first the [[domain concepts|Domain Concepts]] behind the `virtual-repository`: assets, asset types, repositories, import, publish, ingest, disseminate, content APIs, etc. This is the world view that the `virtual-repository` wants clients and plugins to share. 

Once you've done that, you can find out how to use the `virtual-repository`, i.e. get to know its API:

* first, you may want to figure out what [[type of client|Applications, Plugins, and Extensions]] you are: are you writing an application over the `virtual-repository`? Or are you writing a plugin? Do you want you extend it?

* what we mean by [[standards|Standard Assets]] and how we represent them in the Virtual Repository;
* the [[domain objects|Domain Objects]] with which we model the [[domain concepts|Domain Concepts]];
* some of the [[use cases|Use Cases]] for the Virtual Repository;
* how you [[integrate|Virtual Repository: How to Integrate in Your App]] the Virtual Repository in your app;
* (tbc.)