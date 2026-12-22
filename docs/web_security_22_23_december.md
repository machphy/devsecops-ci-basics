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
