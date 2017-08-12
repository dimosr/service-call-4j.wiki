You can use all the features provided by ServiceCall4j in any possible combination. There is a specific order in which each feature will be performed to every incoming request. This order has been defined, so that there is no interference between the different capabilities provided and also so that different capabilities can cooperate with each other, when needed. That said, the order the features are applied is opaque to you and there should be no reason you should know what's this order. 

However, for completeness, this order is described here along with the corresponding rationale behind design decisions made. You can think of each capability as a _control_ layer on top of your RPC calls. As a result, the order of these layers can be seen below, where the top layers are the one applied first and the lowest ones are the ones to be applied last before dispatching the request to the downstream system:
```
 -------------------------------------------------
 |                 Caching                       |
 -------------------------------------------------
 |                Monitoring                     |
 -------------------------------------------------
 |                 Retrying                      |
 -------------------------------------------------
 |                 Timeout                       |
 -------------------------------------------------
 |                Throttling                     |
 -------------------------------------------------
 |              Circuit Breaker                  |
 -------------------------------------------------
 |                ServiceCall                    |
 -------------------------------------------------
                     |
                     |
                  -------
                  Service
```

Below is the reasoning behind some of the decisions for the selected ordering:
* Caching is above monitoring, so that only actual calls to the service are monitored.
* Monitoring is above retrying and timeouts, so that latency measured is for the total duration of the call (including any retries).
* Retrying is above timeouts, so that retrying can be configured to also retry on timeouts.