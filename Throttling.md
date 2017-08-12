ServiceCall4j provides throttling as another protection mechanism. Using throttling you can prevent your service from overloading your downstream dependencies, when you receive increased load or something else went wrong.

## How to use
To use this capability, you have to let the library know what is the maximum number of requests per second you want to be able to make. The library will automatically keep record of the requests being made for each second. If you exceed your threshold, the excessive requests will fail with a `ThrottledException` (defined by the library).

To enhance your service call with throttling, use the following code:
```java
long maxRequestsPerSecond = 1000;
ServiceCall<RequestType, ResponseType> enhancedCall = new ServiceCallBuilder<>(existingCall, callID)
                .withThrottling(maxRequestsPerSecond)
                .build();
```