**ServiceCall4j** can also timeout very slow requests on your behalf. This can be used in time-sensitive use-cases, where a specific latency SLA has to be maintained no matter what. For example, if a request is composed of 20 sub-requests and it has to be completed in a specific time, then it makes sense to fail any of the sub-requests that are very slow and return a less accurate, but fast response.

## How to use
To use this feature, you have to provide the maximum time that each request can take. After this time has ellapsed, every request will fail with a `UncheckedTimeoutException` (defined by ServiceCall4j). You also have to provide the ExecutorService, which will be used to execute the requests.

An example of enabling timeouts is below:
```java
Duration timeoutThreshold = Duration.ofMillis(1000);
executor = new ThreadPoolExecutor(100,100,0L,TimeUnit.MILLISECONDS,new LinkedBlockingQueue<>());
ServiceCall<RequestType, ResponseType> enhancedCall = new ServiceCallBuilder<>(existingCall, callID)
                .withTimeouts(timeoutThreshold, TimeUnit.MILLISECONDS, executor)
                .build();
```