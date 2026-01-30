# REST vs GraphQL:

## 1. Over-fetching and Under-fetching

In the context of REST APIs, over-fetching occurs when a client receives more data than it actually needs. This happens because REST endpoints return fixed data structures.  

Under-fetching occurs when a REST endpoint does not provide all the data required and results to multiple requests to different endpoints to assemble the data required.

GraphQL solves  problems through its query language.  the client specifies exactly which fields it needs. The server responds with only that data. This eliminates over-fetching and avoids under-fetching by allowing related data to be fetched in a single query search.



## 2. Endpoint and Schema Philosophy

A typical REST API is built around multiple endpoints. Each endpoint has a fixed response structure, which can require frontend developers to adapt UI to backend.

GraphQL uses a single endpoint and a strongly-typed schema. This schema defines all available types, relationships, and operations.  frontend developers benifits:
- It enables tools support auto-completion, validation, and self-documentation.


## Caching and Complexity

Caching is simpler in REST because each endpoint to a specific URL. Standard HTTP cache responses based on request URLs and headers. REST APIs are easy to integrate with browsers and CDNs.

GraphQL caching is more complex because all requests go through a single endpoint and queries are not specefic.

GraphQL’s flexibility can outweigh its caching challenges in use cases such as **data-heavy dashboards, mobile applications, or rapidly evolving products.
