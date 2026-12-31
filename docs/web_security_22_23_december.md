# Web Security Study Guide: 22-23 December

This guide covers web security topics for an application and response engineering interview:
WAF, SQL injection, XSS, SSRF, HTTP/HTTPS, TLS, API security, rate limiting,
false-positive investigation, and practical incident scenarios.

The interview objective is to identify the attack, validate evidence, choose a
targeted mitigation, protect legitimate traffic, and communicate clearly.

## WAF Architecture

A Web Application Firewall (WAF) is an application-layer security control that
monitors and filters HTTP and HTTPS traffic. In a reverse-proxy deployment,
requests pass through the WAF before reaching the origin server.

A WAF can inspect HTTP methods, URI paths, query parameters, headers, cookies,
and request bodies. Common actions are allow, block, log, challenge, and rate
limit. WAF protection supplements, but does not replace, secure application
code.

### Interview answer

> A WAF monitors and filters HTTP and HTTPS traffic at the application layer.
> It detects attacks such as SQL injection and cross-site scripting, then allows,
> blocks, challenges, logs, or rate-limits requests. It is an additional layer
> and must be used together with secure application design.

## SQL Injection

SQL injection occurs when an application uses untrusted input to alter database
queries. Potential impacts include authentication bypass, unauthorized data
access, data modification or deletion, and sensitive information exposure.

Common types include in-band, error-based, union-based, blind, and time-based
SQL injection. Investigate suspicious SQL keywords, unusual parameters,
database errors, repeated suspicious requests, WAF rule matches, and application
logs.

Mitigation includes parameterized queries, input validation, least-privilege
database accounts, secure error handling, secure application code, and
appropriately scoped WAF rules.

## Cross-Site Scripting

Cross-Site Scripting (XSS) lets an attacker execute malicious scripts in a
victim's browser within a trusted website's context. Stored XSS persists on a
server or in a database, reflected XSS returns from a request, and DOM-based
XSS arises from client-side JavaScript manipulation.

XSS can compromise sessions, expose data, perform unauthorized browser actions,
alter page content, or support phishing. Investigate script-related request
content, suspicious URL parameters, unexpected JavaScript execution, and WAF
XSS rule matches.

Mitigation includes context-aware output encoding, input validation, a
Content Security Policy, secure cookie attributes, safe DOM handling, and
appropriately scoped WAF rules.

## Server-Side Request Forgery

Server-Side Request Forgery (SSRF) tricks an application server into making
unintended requests to internal or external destinations. It can expose private
services, cloud metadata, internal information, or resources reachable only
from the application network.

Investigate URL parameters, unexpected outbound connections, private or
loopback destinations, internal hostnames, and cloud metadata access.

Mitigate SSRF with destination allowlists, resolved-IP validation, blocking
private and link-local destinations unless explicitly required, outbound access
restrictions, redirect validation, and network segmentation.

## HTTP, HTTPS, and TLS

HTTP communicates over the application layer on port 80 and does not itself
provide encryption. HTTPS is HTTP protected by TLS on port 443. TLS provides
confidentiality, integrity, and server authentication.

During a TLS handshake, the client sends supported parameters, the server
selects settings and presents its certificate, the identities and keys are
established, and both sides derive session keys for encrypted communication.
The description may simplify modern TLS 1.3 details but should preserve the
main security properties.

Useful interview terms include SSL (deprecated), TLS, certificate, Certificate
Authority (CA), Server Name Indication (SNI), and TLS termination at an edge or
proxy.

## API Security

APIs allow software systems to exchange data over defined interfaces. Common
risks include broken authentication, broken object-level authorization (BOLA),
excessive data exposure, injection, lack of rate limiting, and sensitive data
exposure.

Protect APIs with strong authentication, object-level authorization checks,
OAuth 2.0 or OpenID Connect when appropriate, input validation, schema validation,
HTTPS/TLS, sensitive-data minimization, rate limiting, and detailed monitoring.

Investigate endpoint access, authentication failures, authorization violations,
request patterns, response codes, and unusual data returned by API responses.

## Rate Limiting

Rate limiting controls how frequently a client, user, IP address, or API key can
make requests. It can reduce brute-force attempts, API abuse, request floods,
and denial of service pressure. HTTP 429 means Too Many Requests, and a
`Retry-After` header may explain when to retry.

Common algorithms include fixed window, sliding window, token bucket, and leaky
bucket. Production limits should account for endpoint sensitivity, normal
traffic baselines, bursts, client identity, and customer-specific needs.

Rate limiting is distinct from WAF inspection: a WAF identifies malicious
content and patterns, while rate limiting controls request frequency.
For request-rate calculations, algorithm tradeoffs, and operational guidance,
see the [rate limiting basics guide](api_security/rate_limiting_basics.md).

## False-Positive Investigation

A false positive occurs when legitimate activity is incorrectly classified as
malicious. It differs from a false negative, where an attack is incorrectly
allowed. True positives and true negatives represent correct detection and
allow decisions.

For a reported blocked login or other customer impact:

1. Identify the affected endpoint, users, source IPs, and start time.
2. Review the WAF rule ID, action, URI, method, timestamp, and relevant logs.
3. Validate whether the request is malicious and whether an application
   deployment changed request formats.
4. Compare the affected rule across multiple legitimate requests.
5. Apply a narrowly scoped exception or tune the exact rule, parameter, or
   endpoint after validation.
6. Test legitimate traffic, monitor malicious traffic, and document the
   incident and result.

Do not disable the entire WAF without evidence. A complete disable may restore
legitimate traffic but also remove protection from real attacks.

## Practical Interview Scenarios

### SQL Injection Alert

For a suspicious SQL injection alert, review matched parameters, endpoint,
timestamp, source, WAF rule ID, application logs, database errors, and repeated
activity. Verify whether the request contains attacker-controlled SQL syntax or
matches legitimate application data.

### XSS False Positive

Confirm the matched rule and request context, inspect the response and application
format, test the same flow safely, and compare results across users. If
confirmed, tune only the relevant rule, parameter, or endpoint.

### SSRF Detection

Suspect SSRF when an application server makes unexpected outbound requests to
private addresses or cloud metadata. Investigate URL inputs, redirects, DNS
resolution, destination addresses, and application/server network logs.

### API Abuse

Determine whether a 20x request increase is a legitimate usage spike or abuse.
Compare baselines, endpoint sensitivity, client identity, user-agent, geography,
response codes, authentication failures, and traffic distribution before
applying targeted limits or blocks.

### TLS Certificate Error

Check certificate and chain validity, hostname/SAN coverage, expiry, issuer,
TLS policy, SNI routing, and DNS or proxy configuration.

## Interview Revision Checklist

| Topic | Core Purpose |
| --- | --- |
| WAF | Detect and control malicious HTTP/HTTPS requests |
| SQL injection | Prevent database-query manipulation |
| XSS | Prevent malicious script execution in a browser |
| SSRF | Prevent unintended server-side outbound requests |
| HTTP/HTTPS | Understand plain versus TLS-protected web communication |
| TLS | Provide confidentiality, integrity, and authentication |
| API security | Protect interfaces, identities, authorization, and data |
| Rate limiting | Control request frequency |
| False positive | Avoid incorrectly blocking legitimate traffic |

For each attack, practise a 60-90 second explanation covering cause, impact,
detection indicators, and mitigation.
