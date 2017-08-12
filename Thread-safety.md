**ServiceCall4j** has been developed taking thread-safety into account. 

As a result, the following provided capabilities are all thread-safe:
* Throttling
* Circuit Breaker
* Timeout
* Retrying
This means that you can create a single instance of your RPC, enhance it with ServiceCall4j and use this instance from multiple threads, being sure that all the capabilities will work as expected and without any incosistencies under high load. This is highly needed in web server applications, where requests are handled by multiple threads and calls to a downstream system can be made from multiple threads concurrently.

Note: The caching capability is not guaranteed to be thread-safety, since its thread safety is dependent upon the cache that will be used. If you use the default cache provided by the library, the implementation is thread-safe. However, if you use your custom cache, you have to make sure that your implementation is thread-safe.