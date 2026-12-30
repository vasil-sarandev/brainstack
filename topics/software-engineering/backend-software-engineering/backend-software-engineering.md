# Backend Software Engineering

#topic

Building web services: HTTP, APIs, auth, security, and how servers talk to clients.

Related: [Databases](../databases/databases.md) · [System Design](../system-design/system-design.md) (distributed systems, caching, messaging) · [Software Design and Architecture](../software-design-and-architecture/software-design-and-architecture.md) (OOP, architectural styles) · [DevOps](../../devops/devops.md) (CI/CD, containers, deployment)

---

## Resources

- **Deep Dives**
  - [Authentication](deep-dives/authentication.md)

---

## Internet & HTTP

The Internet is a global network that uses TCP/IP protocols for communication.

**HTTP:** A request-response protocol that defines how messages are formatted and transmitted, and how web servers and browsers should respond.

- **Methods:** `GET` (retrieve), `POST` (submit), `PUT` (replace), `PATCH` (modify), `DELETE` (remove)
- **Status Codes:** `1xx` (Informational), `2xx` (Success), `3xx` (Redirection), `4xx` (Client Error), `5xx` (Server Error)

---

## Hosting & DNS

**Hosting** provides server resources to store and deliver applications over the internet:

- **Shared Hosting:** Multiple websites on one server
- **Dedicated Hosting:** One server per user
- **Cloud Hosting:** Scalable, distributed resources
- **VPS (Virtual Private Server):** Isolated environments on a shared server

**DNS (Domain Name System):** Translates domain names into IP addresses.

---

## APIs

APIs allow software components to communicate:

- **REST:** Stateless, resource-based APIs.
- **GraphQL:** Flexible querying with a single endpoint.
- **gRPC:** Efficient, binary-based communication.
- **OpenAPI (Swagger):** Standardized API documentation.

---

## Authentication & Authorization

**Authentication**: Proves identity (e.g., JWT, sessions)

**Authorization**: Grants access to resources (e.g., OAuth)

- **JWT** - Open standard for securely transmitting information between parties as a JSON object. A common way to use JWTs is OAuth Bearer Tokens.
- **OAuth** - Open standard for authorization that allows third-party applications to access a user’s resources without exposing their credentials.
- **Basic Authentication** - Simple HTTP authentication scheme built into the HTTP protocol. It works by sending a user’s credentials (username and password) encoded in base64 format within the HTTP header.
- **Token-based authentication** - Token-based authentication is a protocol which allows users to verify their identity, and in return receive a unique access token. JWT is the most popular implementation of token-based authentication nowadays.
- **Cookies / Session-based Authentication** - Server-managed authentication. When a user logs in, the server creates a session and sends a unique identifier (session ID) to the client as a cookie. This cookie is then sent with every subsequent request, allowing the server to identify and authenticate the user.

---

## Web Security

Web security refers to protective measures taken by developers to safeguard web applications from threats that could impact the business.

### Hashing, Encryption, and Encoding

- **Hashing** — irreversible (one-way) function producing a fixed-length output called a hash, uniquely representing the input. E.g., SHA, MD5
- **Encryption** — reversible (two-way) function transforming input into ciphertext and back. E.g., AES, RSA
- **Encoding** — reversible transformation of data into a specified format. E.g., base64.

### Public-key Cryptography

Also known as asymmetric cryptography. Uses a pair of keys — private and public.

Messages are signed using the **private key**, and authenticity can be verified with the **public key**. Without the private key, it is computationally infeasible to derive it from the public key.

### Secure Communication Protocols

- **TLS/SSL (HTTPS)**: Protocols securing data transmission over networks via encryption.
- **SSH**: Secure Shell protocol for encrypted remote login and command execution.
- **OAuth / OpenID Connect**: Protocols for delegated authorization and authentication in modern web apps.

### Common Web Vulnerabilities

- **SQL Injection**: Injecting malicious SQL to manipulate databases via input.
- **Cross-Site Scripting (XSS)**: Injecting malicious scripts into trusted websites, executing in other users’ browsers.
- **Cross-Site Request Forgery (CSRF)**: Forcing authenticated users to perform unintended actions.
- **Insecure Direct Object References (IDOR)**: Accessing unauthorized resources by manipulating IDs.
- **Security Misconfiguration**: Poor configuration of servers, frameworks, or databases leading to vulnerabilities.

---

## Testing

- **Unit:** one function/class in isolation, dependencies mocked
- **Integration:** several components together (e.g. service + real DB)
- **Functional / end-to-end:** the system through its public interface

Running them in a pipeline: [Deployment & Release Engineering](../../devops/deployment-and-release-engineering/deployment-and-release-engineering.md)

---

## Web Servers

Serve and process HTTP content:

- **Static web servers** - A static web server, or stack, consists of a computer (hardware) with an HTTP server (software). We call it "static" because the server sends its hosted files as-is to your browser.
- **Dynamic web servers** - A dynamic web server consists of a static web server plus extra software, most commonly an application server and a database. We call it "dynamic" because the application server updates the hosted files before sending content to your browser via the HTTP server.

**Popular Servers:** Nginx, Apache, IIS

---

## Real-Time Data

Deliver low-latency data to clients:

- **WebSockets:** Bi-directional, persistent
- **SSE:** Server-push over HTTP
- **Long Polling:** Hold open until data
- **Short Polling:** Periodic checks

---

## Observability

Ability to infer internal system state from outputs:

- **Metrics:** Numeric time-series
- **Logs:** Text-based events
- **Traces:** End-to-end request path

**Tools:** [Prometheus & Grafana](../../../technologies/prometheus-grafana/prometheus-grafana.md), ELK Stack, OpenTelemetry

---
