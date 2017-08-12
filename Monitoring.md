**ServiceCall4j** can also provide metrics around the capabilities provided by the library. As a result, you are able to monitor the operation of your calls, including for example how many times and for how much time a circuit breaker was open, how many retries are being performed, how many of the requests have been timed out or if there were any requests that were throttled.

By enabling monitoring for ServiceCall4j, you enable latency monitoring of all requests made to the downstream system, while you also enable monitoring for all the enabled capabilities, as mentioned above.

## How to use
There are multiple platforms/systems, where you can emit metrics. Some widely used are the following ones:
* [AWS Cloudwatch](https://aws.amazon.com/cloudwatch)
* [GCP Stackdriver](https://cloud.google.com/stackdriver)
* [Graphite](https://graphiteapp.org/)
* [Prometheus](https://prometheus.io/)
* and many many more..

ServiceCall4j can emit metrics in any platform you are using. In order to use the monitoring capabilities of ServiceCall4j, you have to provide the library with a component, which will emit the metrics to your preferred platform. From this point on, the library will automatically emit the metrics using your component for the capabilities that you have enabled.

To achieve that, you must provide a component that complies with the `MetricsCollector` interface defined by ServiceCall4j:
```java
public interface MetricsCollector {
    void putMetric(String namespace, double value, Instant timestamp);
}
```
The first parameter corresponds to the namespace, under which the metric will be available, the second the emitted value for the metric and the last one is the timestamp, which can potentially be used by some of the monitoring systems for more accurate time calculations.

After you have created this component, you can enable all the monitoring capabilities of ServiceCall4j using the common builder in the following way:
```java
ServiceCall<RequestType, ResponseType> enhancedCall = new ServiceCallBuilder<>(existingCall, callID)
                .withMonitoring(metricsCollector)
                .build();
```
Note: the callID will be included in the final namespace of the metrics emitted, so that you can differentiate between different calls.

## Emitted Metrics
Below you can find the metrics emitted for each of the capabilities provided by the library:

| Capabilities  |          Emitted Metric        |     Semantics of metric     |
| ------------- | ------------------------------ | --------------------------- |
|    Caching    |              (-)               |               (-)           |
|   Retrying    | ServiceCall.[CallID].Retries   | Number of retries performed |
|   Timeout     | ServiceCall.[CallID].Timeouts  | Number of timeouts performed|
|   Throttling  |   ServiceCall.[CallID].Throttling    | Numer of throttled requests |
| CircuitBreaker| ServiceCall.[CallID].CircuitBreaker.state.[state] | State of circuit breaker (OPEN,HALF_OPEN,CLOSED)|
| Monitoring    | ServiceCall.[CallID].latency   | Latency of response's latency (not including cached ones) |

Note: ServiceCall4j does not attempt to emit metrics for the provided caching capabilities, because most of the available caching solutions provide metrics independently.

## Example
A demo of using the monitoring capabilities of ServiceCall4j in combination with Graphite can be found in this [repo](https://github.com/dimosr/service-call4j-demo).