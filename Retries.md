**ServiceCall4j** can also be used to execute retries of failed requests on your behalf. The retrying mechanism can also be configured to retry timed out requests. You can also adjust the retrying mechanism, by providing your custom values for the backoff policy, maximum number of retries etc.

## Introduction
By nature, not all failed requests should be retried. There are requests that are not retryable, such as requests with invalid input (or 4XX HTTP codes), while there are requests that are potentially retryable, such as timed out requests or 5XX HTTP codes. As a result, ServiceCall4j only retries request failures that have been tagged as retryable by you. More specifically, ServiceCall4j defines a new type of exception, called `RetryableException` and only retries this type of exceptions. As a result, you should throw this type of exception for retryable failures from your calls.

Furthermore, there are various retrying mechanisms that can be used:
* **Zero backoff**: the retry will be performed directly after the failure, without any delay
* **Constant backoff**: the retry will be performed after a specific time has ellapsed after the failure
* **Linear backoff**: the retry will be performed after a time has ellapsed after the failure, where this time increases linearly by the provided increment
* **Exponential backoff**: the retry will be performed after a time has ellapsed after the failure, where this time increases exponentially by the provided increment

Note: There is a tradeoff when selecting some of these mechanisms. Performing retries without any delay can provide lower response latency. However, in situations of extremely high failure rate, you can potentially overload your downstream dependencies by increasing the load, while they are still suffering. On the other hand, the exponential backoff will protect from these overload scenarios, but it will also impose increased latency for reach retry.

## How to use
By default, ServiceCall4j will perform retries without any delay. You can enable retries without any delay in the following way:
```java
int maxRetries = 3;
boolean retryOnTimeout = true;
ServiceCall<RequestType, ResponseType> enhancedCall = new ServiceCallBuilder<>(existingCall, callID)
                .withRetrying(retryOnTimeout, maxRetries)
                .build();
```

If you want to use a different backoff policy, you can do it as well in the following way:
```java
int maxRetries = 3;
boolean retryOnTimeout = true;
BackoffPolicy policy = BackoffPolicy.EXPONENTIAL_BACKOFF;
Duration delay = Duration.ofMillis(250);
ServiceCall<RequestType, ResponseType> enhancedCall = new ServiceCallBuilder<>(existingCall, callID)
                .withRetrying(policy, delay, retryOnTimeout, maxRetries)
                .build();
```