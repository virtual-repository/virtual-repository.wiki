Now that [`Listman`](Application API) has [initialised](Initialisation) the `virtual-repository`, it can concentrate on _asset discovery_. 

> Typically, this is not a one-shot process, applications can discover and re-discover assets at any time. `Listman` does it at startup, so that it can show assets to users straight away. It does it again whenever users want to "refresh" the list of assets they can import.

`Listman` deals with CSV codelists and SDMX codelists, so it asks for assets of these two types. Here it waits until it has them:

```java
import static  ....Tabular.*
import static ....Sdmx.*
...
repo.discover(csv-codelist,sdmx-codelist).blocking();
```

`csv-codelist` and `sdmx-codelist` are static constants for the two types. They tell the `virtual-repository` to target only repositories that can disseminate them. The `virtual-repository` finds the plugins that handle those repositories, and tells them to go there and fetch the assets. 

> The `virtual-repository` parallelises discovery across its plugins. 

The invocation returns with the number of newly discovered assets, in case it's worth showing to user or acting upon in some other way: 

```java
int newAssets = repo.discover(csv-codelist,sdmx-codelist).blocking();
```

The assets themselves remain instead _inside_ the `VirtualRepository` instance. `Listman` can pull them out with a loop:

```java
for (Asset a : repo) {...}
```

or as a stream:

```java
...repo.stream()...
...repo.parallelStream()...
```

`Asset` instances have identifiers, names and zero or uniquely named properties. `Listman` extracts this information and builds the UI that users browse to select codelists for import, e.g.:

```java
repo.discover(csv-codelist,sdmx-codelist).blocking();

for (Asset a : repo) {

 ...a.id()...
 ...a.name()...
 a.properties().forEach({...});

}
```

> **Q: What happens if one or more repositories fail?**

> **A:** The error is logged, but the process continues. Failing repositories do not contribute assets.

>-----------------

> **Q: Do I  really need to wait for discovery to complete?**

> **A:** No, if you ask differently. This is a first option:

> ```java
Future<Integer> future = repo.discover(csv-codelist,sdmx-codelist).withoutBlocking();
```
> you can now keep going about your business and wait for the output later, when you are ready for it.

> A second and better option for asynchronous discovery is to be notified when new assets arrive from a repository, or when discovery has completed. You can move to this "push" approach as follows:

> ```java
import static ....VirtualRepository.*;
...
DiscoveryObserver observer = new DiscoverObserver(){
    public void onCompleted() {...}
    public void onNext(Asset asset) {...}
});
...
repo.discover(csv-codelist,sdmx-codelist).notifying(observer);
```

> This is a good starting point to enter into a full-blown "reactive" programming paradigm, e.g. by bridging to [Rxjava](https://github.com/ReactiveX/RxJava):

>```java
Observable<Asset> rxobservable = Observable.create(
      rxobserver->{
          repo.discover(csv-codelist,sdmx-codelist).notifying(new DiscoveryObserver() {   
            
>              public void onCompleted() { rxobserver.onCompleted();}
             public void onNext(Asset a) {rxobserver.onNext(a);}
          });
       }
);
```

>-----------------

> **Q: Is there a timeout I can control?**

> **A:** There is a default timeout but you can override it:

> ```java
import static java.time.Duration.*;
...
repo.discover(csv-codelist,sdmx-codelist).timeout(ofSeconds(10))...;
```
> the timeout is a maximum idle time, i.e. longest time in which no new assets are discovered. If that expires, discovery completes with whatever assets have come back so far. 

> Timeouts are honoured in `blocking()` and `notifying()` modes, in both cases with a `java.util.concurrent.TimeoutException`. If you go `withoutBlocking()`, however, any timeout you may have set is ignored. In these cases, use the "poll"-like overload of `Future.get()` instead, and deal there with the `TimeoutException`.

> ---------------
> **Q: Can I restrict further the target repositories?**

> **A:** Yes:

> ```java
Repository repo1, repo2, ... ;
...
repo.discover(csv-codelist,sdmx-codelist).over(repo1,repo2,..)...;
```

> ---------------
> **Q: Do I have always to specify the types I want to discover?**

> **A:** Not necessarily. If you're happy working with any asset that the installed plugins can retrieve, then you can simply do:

> ```java
repo.discover()...;
```

> This may work if your application handles very generically anything that is thrown at it, or if you've installed plugins that can only handle what you can handle.