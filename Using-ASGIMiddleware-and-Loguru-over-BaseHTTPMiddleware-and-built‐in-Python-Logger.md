# Bye-bye BaseHTTPMiddleWare
When engineering the Aegis Gateway, I replaced the standard tools I initially planned to use: Python’s built-in logging module and FastAPI/Starlette’s BaseHTTPMiddleware, with a pure **ASGI (Asynchronous Server Gateway Interface)** implementation coupled with [Loguru](https://github.com/delgan/loguru).

## 1. The Middleware Layer: ASGI vs. BaseHTTPMiddleware

In FastAPI middleware sits between the network request and the application logic. The standard usage is by subclassing BaseHTTPMiddleware. However, for a high-traffic gateway, this abstraction introduces limitations.

### The Problem with BaseHTTPMiddleware
Because it attempts to evaluate the request and response objects, it disrupts HTTP streaming. If an LLM is streaming tokens back to a user, BaseHTTPMiddleware can cause the stream to buffer, destroying the goal of having the proxy as a silent, unobtrusive watchdog for PII.

Starlette's abstraction is known to cause race conditions with background tasks, sometimes causing them to fire prematurely or silently fail when the middleware intercepts the response.

### The ASGI Advantages

ASGI is a 'low-level' specification that dictates how Python web servers communicate with applications. It operates purely on scope (a dict with metadata), receive (async callable yielding incoming bytes), and send (async callable yielding accepting outgoing bytes).

Aegis Gateway intercepts the byte stream, extracts the necessary audit data, and passes the stream untouched to FastAPI. No blocked streams, and zero context-switching overhead.

## 2. The Observability Layer: Loguru vs. Standard Python Logging
To integrate with enterprise SIEM platforms like Splunk or ELK, logs must be strictly formatted JSON objects. Loguru provides ease of use with no boilerplate (as advertised!)

### The Friction of Standard Logging
Python’s built-in logging library works best for flat text files. Forcing customisation to output dynamic JSON with custom Formatter classes, handling complex serialization, and interfering with global configuration state (messy and a no-no for me).

Binding contextual data (like a request_id or user_id) to every log generated during a single HTTP request also needed workarounds, such as LoggerAdapter classes.

### Loguru is Beautiful
Loguru solves the problem by treating logs as structured data rather than text strings.

With a **single** parameter (serialize=True), Loguru automatically formats the timestamp, log level, and message into a perfectly valid JSON object, ready for SIEM ingestion.

Loguru allows us to temporarily bind variables to the logger context (logger.bind(request_id=..., user_id=...)). Any log emitted during that specific request flow automatically inherits that metadata.

Suddenly two of my biggest issues are solved...

## Resources
[BaseHTTPMiddleware causes 'hanging'](https://flavioclesio.com/basehttpmiddleware-as-anti-pattern)
[Loguru Repository](https://github.com/delgan/loguru)
[Logging in FastAPI](https://apitally.io/blog/fastapi-logging-guide)
[Custom Middleware - ASGIMiddleware Example](https://oneuptime.com/blog/post/2026-02-03-fastapi-custom-middleware/view#pure-asgi-middleware)

