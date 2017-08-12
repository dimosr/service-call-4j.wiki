ServiceCall4j also provides a circuit breaker mechanism. There are various resources with detailed discussions about what a Circuit breaker is, so feel free to read more about them. As a starting point, you can visit:
- [Martin Fowler's Circuit Breaker](https://martinfowler.com/bliki/CircuitBreaker.html)
- [Microsoft's Circuit Breaker](https://docs.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker)

## Introduction
Briefly, the CircuitBreaker provided by ServiceCall4j has 3 states:
- OPEN: the requests do not go through to the downstream system
- HALF_OPEN: a sample of requests go through to test if the downstream system is still suffering or is back to normal
- CLOSED: the initial state, where all the requests go through to the downstream system

There are 4 parameters available from the library:
- window of monitored requests: this is the number of requests that are taken into account, when the circuit breaker is CLOSED, to monitor the health of the downstream system.
- minimum failing requests: the number of requests (in the monitored window), after which the circuit breaker transitions from CLOSED to OPEN state.
- consecutive successful requests: the number of consecutive successful requests, after which the circuit breaker transitions from HALF_OPEN to CLOSED state.
- duration of OPEN state: the duration for which the circuit breaker remains in OPEN state, before it transitions to HALF_OPEN.

## How to use
A ServiceCall4j can either fail the requests, when being in OPEN state, or return a canned request.

To create a circuit breaker that fails the requests, when in OPEN state, you can follow the below approach:
```java
int monitoredRequestsWindow = 100;
int minFailingRequests = 5;
int consecutiveSuccessfulRequests = 10;
int openDurationMillis = 100;
ServiceCall<RequestType, ResponseType> enhancedCall = new ServiceCallBuilder<>(existingCall, callID)
                .withCircuitBreaker(monitoredRequestsWindow, minFailingRequests, consecutiveSuccessfulRequests, openDurationMillis)
                .build();
```

To create a circuit breaker that returns canned requests, when in OPEN state, you have to provide a function with the value that will be returned:
```java
Function<RequestType, ResponseType> dummySupplier = request -> new Object();
int monitoredRequestsWindow = 100;
int minFailingRequests = 5;
int consecutiveSuccessfulRequests = 10;
int openDurationMillis = 100;
ServiceCall<RequestType, ResponseType> enhancedCall = new ServiceCallBuilder<>(existingCall, callID)
                .withCircuitBreaker(dummySupplier, monitoredRequestsWindow, minFailingRequests, consecutiveSuccessfulRequests, openDurationMillis)
                .build();
```