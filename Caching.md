Use **ServiceCall4j** to cache requests made to a service, reducing your latency and the load imposed to the service. The library gives you the flexibility to:
* either use your custom cache (which can be a local or remote/distributed one)
* use the already-integrated Guava cache

ServiceCall4j will automatically query/populate the cache on every request for you. More specifically:
* before every request to the service, it will query the cache and return the cached result, if found, instead of calling the service.
* after every request to the service, it will put the result to the cache.
## Guava Cache
If you prefer to use a Guava cache, the only things you will need are:
* the maximum number of entries the cache should have
* the TTL of the cache entries in milliseconds

Assuming you want a cache with 100 number of entries and a TTL of 150 milliseconds, you could enhance your existing service call, using the following code:
```java
int cacheEntries = 100;
int ttl = 150;
ServiceCall<RequestType, ResponseType> enhancedCall = new ServiceCallBuilder<>(existingCall)
                .withCache(cacheEntries, ttl)
                .build()
```
Note that this solution uses a plain Guava cache, without any loader.

## Custom Cache
If you prefer to use your custom cache, you will have to make sure your cache complies with the interface provided by the library, which is the following:
```java
public interface Cache<K, V> {
    Optional<V> get(K var1);
    void put(K var1, V var2);
}
```
If your cache does not already comply with this interface, you can simply create a decorator on top of it.

Then, you can enhance your existing call with your custom cache with the following lines of code:
```java
ServiceCall<RequestType, ResponseType> enhancedCall = new ServiceCallBuilder<>(existingCall, callID)
                .withCache(yourCache)
                .build()
```
Note:
- The callID is used for the  library to emit logs corresponding to this specific call.
- All the operations on the cache are performed in a synchronous way. As a result, any latency imposed by your custom cache (e.g. if your cache is a distributed/remote one) will be added on top of the service's latency. If you want to avoid that, you can make sure that your cache's `put()` operation is asynchronous.