# Rate Limiting Basics

Rate limiting sets a boundary on how many requests a client can make during a
period of time. It helps protect an application from accidental overload and
abusive use while keeping service available to legitimate users.

## Requests, Traffic, and Load

These related terms describe different things:

* **Request rate** is the number of requests reaching a service over time. It
  is commonly measured in requests per second (RPS) or requests per minute
  (RPM). For example, 120 requests in 60 seconds is an average of 2 RPS.
* **Traffic volume** can mean the amount of data transferred, often measured
  in bytes per second. A few large file downloads can use more bandwidth than
  many small API requests.
* **Server load** is the work required to handle requests. A search or report
  endpoint may use much more CPU, memory, or database capacity than a simple
  health check.

Rate limits usually count requests, but request counts alone do not describe
all resource use. Consider endpoint cost, response size, concurrency, and
upstream service capacity when setting limits.

## Common Rate-Limit Algorithms

### Fixed Window

Count requests in fixed time intervals, such as 60 requests per minute. This
is simple to implement, but a client may send requests at the end of one
window and immediately at the start of the next. That can create a short burst
larger than the nominal limit.

### Sliding Window

Count requests over the most recent interval, such as the previous 60 seconds.
This smooths the boundary between intervals, at the cost of more bookkeeping
than a simple fixed window.

### Token Bucket

Tokens are added to a bucket at a configured rate. Each request consumes a
token. The bucket has a maximum capacity, which allows a limited burst while
still controlling the long-term average request rate.

### Leaky Bucket

Requests are processed or queued at a steady configured rate. This smooths
bursts, but a queue needs a maximum size and a clear policy for requests that
cannot wait.

## Choosing What to Limit

Choose a key that identifies the client or resource fairly and reliably:

* An authenticated user or API key is often more meaningful than an IP
  address.
* IP-based limits can be useful for unauthenticated endpoints, but many users
  may share an address through a company network, mobile carrier, or proxy.
* Apply separate policies to endpoints with different sensitivity or cost,
  such as login, search, and bulk export.
* Combine identity and endpoint when appropriate so one user cannot consume
  the entire allowance for every API operation.

Avoid relying on a client-supplied header as proof of identity. Trust identity
values only when they are established by authenticated application logic or a
trusted proxy configuration.

## Setting a Limit

1. Measure normal request rates and bursts for each endpoint and client class.
2. Identify the service capacity and the impact of expensive operations.
3. Choose a time interval, burst allowance, and client identity key.
4. Start with a conservative policy and observe how it affects legitimate use.
5. Adjust thresholds using production evidence and documented customer needs.

As a simple example, a policy might allow an authenticated client an average
of 10 requests per second with a burst capacity of 20 requests. Those values
are illustrative, not universal defaults: the right values depend on service
capacity and expected usage.

## Handling a Limited Request

When a client exceeds its allowance, respond with HTTP **429 Too Many
Requests**. Include a `Retry-After` header when the service can provide a
useful retry time. Clients should respect the response and avoid retrying
immediately in a tight loop. Where appropriate, clients can use bounded
exponential backoff with jitter.

Return a clear, non-sensitive error response. Do not expose internal counters,
other users' identities, or implementation details.

## Deployment and Operations

* Enforce limits at a trusted gateway or within the application, according to
  the architecture. A gateway can protect shared infrastructure; the
  application can make decisions using authenticated user and endpoint
  context.
* In a multi-instance service, use a shared counter or a gateway that enforces
  limits consistently. Independent in-memory counters on each instance can
  multiply the effective allowance.
* Define behavior for counter-store failures. Choose deliberately whether a
  limited endpoint should fail open or fail closed, based on the risk and
  availability requirements; monitor and alert on that failure.
* Track allowed and limited request counts, endpoint, policy, and a
  privacy-conscious client category. Avoid logging secrets or unnecessary
  personal data.
* Review legitimate-user impact as well as service protection. A limit that is
  too low can block users behind shared networks or break normal client
  workflows.

Rate limiting is one layer of protection, not a substitute for authentication,
authorization, input validation, capacity planning, or monitoring.

## Practice

1. An endpoint gets 300 requests in one minute. What is its average RPS? What
   additional information would you need before deciding whether that is
   normal?
2. Why could a fixed-window limit allow a burst at a window boundary?
3. Which key would you consider for an authenticated API: user ID, API key,
   or source IP? Explain the tradeoffs.
4. A client reports HTTP 429 during a normal workflow. What metrics and policy
   details would you review before changing the limit?
5. Explain why request rate, transferred bytes, and server load are different
   measures.

## Quick Review

| Question | Key point |
| --- | --- |
| What does rate limiting control? | Request frequency for a client or resource |
| What does 429 mean? | Too Many Requests |
| How are bursts allowed safely? | Use an algorithm with an explicit burst policy |
| Why not always limit by IP? | Multiple legitimate users can share one IP |
| What should guide thresholds? | Measured usage, endpoint cost, and service capacity |
