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
