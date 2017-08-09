## Available Features
The features that are provided by the library are the following:
* Caching
* Monitoring
* Retrying
* Timeout
* Throttling
* Circuit Breaker

A brief description of each feature is provided below. For more detailed information and documentation on how to use each feature, visit the corresponding documentation page.

## Caching
This feature can be used for calls that are expensive, so that results are cached and less actual calls are being made to the actual service. Using this feature, you can reduce the latency of your calls and also reduce the load to the actual services.

## Monitoring
This feature can be used to allow the library to emit metrics for the calls being executed. In this way, you will be able to analyse data around the number of calls you are making to other services, latency of responses and other relevant data. Note that this functionality emits automatically the metrics, but you specify where these metrics will be emitted.

## Retrying
This feature can be used to retry failed calls to other services. This can help in case where transient failures are frequent, so retrying could reduce the number of failures. Several parameters of the retrying mechanism are available for fine-tuning through the library, such as maximum number of retries, time between retries etc.

## Timeout
This feature can be used, so that requests that take too long are timed out and a response is provided. This can be beneficial in scenarios, where it's more valuable to return a faster, while less accurate response than a very slow, but completely accurate response.

## Throttling
This feature can be used to make sure that you will never create excessive load in a specific service, protecting them from being overwhelmed. You can define the maximum number of calls per second that you will be capable of making to a specific service.

## Circuit Breaker
This feature can be used to make sure that you stop calling another service, when you know that it has already crashed, helping the service to come back. There are several parameters, which you can use to define at what point you should consider another service as suffering an outage and everything else will be automatically executed by the library.