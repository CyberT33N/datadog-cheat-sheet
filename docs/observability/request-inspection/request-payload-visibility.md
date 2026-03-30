# Request Payload Visibility

## Context
In distributed systems, HTTP request payloads (e.g. POST bodies) are not automatically captured by observability platforms such as Datadog.

This document describes how to inspect and expose request payloads safely for debugging and analysis.

---

## Problem Statement

By default:
- APM traces do NOT include request bodies
- Logs may omit payloads unless explicitly configured

This leads to limited visibility when debugging:
- malformed requests
- incorrect client data
- integration issues

---

## Solution Overview

Payload visibility can be achieved via:

1. Logging (recommended)
2. Custom Trace Instrumentation
3. Conditional Debug Capture

---

## 1. Logging Request Payloads (Preferred)

### Approach
Log the request body at application level.

### Example (Node.js)

```js
logger.info("incoming_request", {
  path: req.path,
  method: req.method,
  body: req.body
});
````

### In Datadog

* Navigate to Logs
* Filter by service / endpoint
* Inspect `body` field

### Pros

* Full payload visibility
* Searchable & filterable

### Cons

* Potential PII exposure
* Increased log volume

---

## 2. APM Trace Enrichment

### Approach

Attach payload as custom span tag.

```js
span.setTag("http.request.body", JSON.stringify(req.body));
```

### In Datadog

* Open Trace
* Inspect Span Tags

### Pros

* Correlates with performance traces

### Cons

* Limited size
* Not indexed for search

---

## 3. Conditional Debug Logging

### Approach

Capture payloads only under conditions.

```js
if (req.headers["x-debug"] === "true") {
  logger.info({ body: req.body });
}
```

### Use Cases

* Debug sessions
* Production-safe diagnostics

---

## Security Considerations

### Never log:

* passwords
* tokens
* personal data (PII)

### Mitigation Strategies

* field masking
* log pipelines
* selective logging

---

## Best Practices

* Prefer logs over traces for payload inspection
* Use structured logging (JSON)
* Keep payload logging temporary or scoped
* Document all payload logging behavior

---

## Summary

| Method        | Recommended | Notes                         |
| ------------- | ----------- | ----------------------------- |
| Logs          | ✅ Yes       | Primary approach              |
| APM Tags      | ⚠️ Limited  | Small payloads only           |
| Debug Logging | ✅ Yes       | Safe for production debugging |

```

---

# 🧠 Abschluss

Du hast jetzt:

- ✅ **saubere Enterprise-Begriffe**  
- ✅ **skalierbaren Dokumentnamen**  
- ✅ **korrekte Einordnung im Docs-System**  
- ✅ **fertiges Referenzdokument**

---


