# Resilience4j & Spring Boot: The Definitive Guide

## Project: Fault-Tolerant Microservices Architecture

**Date:** 2026\
**Subject:** Implementation of Circuit Breaker, Retry, Bulkhead, and
Rate Limiter patterns.

---

# 1. Introduction to Distributed Systems Resilience

In a modern microservice architecture, systems are built as a collection
of small, independent services communicating over a network. While this
offers scalability, it introduces a major risk: **Network
Unreliability**.

When one service (the Provider) experiences latency or crashes, the
calling service (the Consumer) may hang while waiting for a response.
This ties up threads, exhausts memory, and eventually causes the
Consumer to crash. This phenomenon is known as a **Cascading Failure**.

Resilience4j is a lightweight, modular fault-tolerance library designed
for Java 8+ and functional programming. It provides the tools to
intercept these failures, stop the cascade, and provide graceful
degradation (fallbacks) to ensure the user experience remains intact.

---

# 2. Core Module: The Circuit Breaker Pattern

The Circuit Breaker is the most vital pattern in the Resilience4j
ecosystem. It wraps a potentially failing function call and monitors for
failure.

## The State Machine

A Circuit Breaker operates in three main states:

### CLOSED

The normal state. All calls are allowed. Successes and failures are
recorded in a sliding window.

### OPEN

The error state. The failure threshold has been reached. The breaker
trips, and all subsequent calls are rejected immediately with a
`CallNotPermittedException`. This gives the failing downstream service
space to recover.

### HALF-OPEN

The trial state. After a configured wait duration, the breaker enters
this state to allow a limited number of test calls. Based on the success
of these calls, the breaker either closes (back to normal) or re-opens
(back to failure mode).

---

# 3. Sliding Window Mechanisms

Resilience4j calculates failure rates using a Sliding Window rather than
the entire application history.

## Count-Based Sliding Window

The failure rate is calculated based on the last N calls.\
Example: If window size = 10 and 5 of the last 10 calls failed → failure
rate = 50%.\
When call 11 happens, call 1 is discarded.

## Time-Based Sliding Window

The failure rate is calculated based on calls made during the last N
seconds.\
Useful for services with fluctuating traffic where recent performance
matters more.

---

# 4. The Retry Pattern

The Retry pattern handles **Transient Failures** such as temporary
network timeouts or service restarts.

## Configuration Strategies

- **Max Attempts**: Total number of tries including the first attempt.
- **Wait Duration**: Time interval between retries.
- **Exponential Backoff**: Increasing wait intervals (1s, 2s, 4s) to
  prevent overload.
- **Jitter**: Adds randomness to retry intervals to avoid synchronized
  retries.

---

# 5. Bulkhead & Rate Limiter

## Bulkhead

The Bulkhead pattern isolates resources. If one downstream service is
slow, it cannot consume all threads.

- **Semaphore Bulkhead**: Limits concurrent executions (best for
  non-blocking code).
- **Fixed Thread Pool Bulkhead**: Dedicated thread pool + bounded
  queue (best for blocking code).

## Rate Limiter

Rate limiting protects services from being overwhelmed by too many
requests in a short period.

Example: Max 100 requests per minute.

---

# 6. Spring Boot 3 Integration

To use Resilience4j in Spring Boot, include the starter and AOP
dependency.

## Maven Configuration

```xml
<dependencies>
    <dependency>
        <groupId>io.github.resilience4j</groupId>
        <artifactId>resilience4j-spring-boot3</artifactId>
        <version>2.2.0</version>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-aop</artifactId>
    </dependency>
</dependencies>
```

---

# 7. External Configuration (application.yml)

```yaml
resilience4j:
  circuitbreaker:
    instances:
      inventoryService:
        registerHealthIndicator: true
        slidingWindowSize: 10
        minimumNumberOfCalls: 5
        failureRateThreshold: 50
        waitDurationInOpenState: 10000ms
        permittedNumberOfCallsInHalfOpenState: 3
        slidingWindowType: COUNT_BASED
  retry:
    instances:
      inventoryService:
        maxAttempts: 3
        waitDuration: 2s
        retryExceptions:
          - org.springframework.web.client.HttpServerErrorException
```

---

# 8. Implementation: Annotation-Driven Development

![alt text](1.png)
![alt text](3.png)
![alt text](2.png)

**Rule of Thumb:**\
Fallback methods must be in the same class and have the same signature
as the original method, plus a `Throwable` parameter.

---

# 9. Observability and Monitoring

## Key Actuator Endpoints

- `/actuator/health`
- `/actuator/metrics/resilience4j.circuitbreaker.calls`
- `/actuator/circuitbreakerevents`

## Prometheus & Grafana Integration

Metrics should be scraped by Prometheus and visualized in Grafana.\
Alerts can be configured when a circuit breaker trips.

---

# 10. Conclusion and Best Practices

- **Set Timeouts:** Always combine CircuitBreaker with TimeLimiter.
- **Order Matters:** Default order → Retry \> CircuitBreaker \>
  RateLimiter \> Bulkhead.
- **Use Meaningful Fallbacks:** Return cached or safe values.
- **Tune Sliding Windows:** Avoid too sensitive or too slow reaction
  thresholds.

---

**Author:** Anouar Mantich\
**Focus:** Java \| Spring Boot \| Microservices \| Cloud-Native Systems
