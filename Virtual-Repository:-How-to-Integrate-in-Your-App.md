To integrate `virtual-repository` in your app, you first create a `VirtualRepository` object, typically when the application starts. One way to do this is to instantiate the default implementation of the `VirtualRepository` interface:

```java
VirtualRepository repo = new Repository();
```

Although you can create as many instances as you like, it's a good idea to use a single repository in your application, first and foremost because each instance will perform independent asset discovery, which is an expensive operation. It's your responsibility to share a repository among all classes that need it. In very simple cases, you can pass it around as a parameter. More often, you will want to make it available from some factory class.

If you are using _dependency injection_ (DI) to simplify matters, you will ask your DI container to create a `VirtualRepository` for you. How you do this depends pretty much on the container and/or how you configure it, e.g.: 

* if you use Spring with XML configuration, you define a bean for the repository in the configuration file, e.g.:

```xml
<bean class="org.virtualrepository.impl.Repository" /> 
```

* if you use Spring with programmatic configuration, you invoke the constructor above within some @Configuration class of yours, e.g.:

```java
@Configuration
public class MyConfig {
  … 
  @Bean
  public VirtualRepository repo() {
      return new Repository();
  }
  … 
}
```

* if you use Guice, you define a bind directive in your binding modules, e.g.: 

```java
public class MyModule extends AbstractModule {
  @Override 
  protected void configure() {
     … 
     bind(VirtualRepository.class).to(Repository.class).in(Singleton.class);
     … 
  }
}
```

And if you are using CDI you define a factory method in any CDI-enabled class of your choice and annotate with  @Produces, e.g.:

```java
@Produces @Singleton
public VirtualRepository repo() {
   return new Repository();
}
```

In all cases above, you then inject the `VirtualRepository` object in all classes that need it, e.g using standard annotations and constructor injection:

```java
@Inject
MyClass(VirtualRepository repo) {...}
```

Whether it is created by you or by the DI container, the repository scans the classpath for available plugins, validates them, initialises them and makes them ready for later use. Each plugin contributes one or more `RepositoryService`s to the repository, hence the ability to import/publish assets of given types into/from your app. With it, your "hood" gets bigger.

Plugins may have their own configuration, i.e. will let you have a say on how they should operate inside the repository.  Typically, you will be able to provide _deployment-time configuration_ as system properties, or by dropping some property files or XML files on your classpath. The documentation of the plugins will indicate all the relevant names, formats and options. 

Some plugins may also support _runtime configuration_. The typical example is a plugin that can contribute multiple `RepositoryService`s to the repository. The plugin can then give you the possibility to add new ones at runtime, as their configuration becomes known to you. For example, you may ask your users to configure a new repository service of a given type, and at point add a corresponding `RepositoryService` to the repository, e.g.:

```java
RepositoryService yetAnother = …;
repo.services().add(yetAnother);
```

Ok, now you have your `VirtualRepository` around you app ready to do some import and publication work.
