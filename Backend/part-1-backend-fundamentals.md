# Senior Backend Engineer — Interview Master Guide

Interview questions for senior backend roles (5+ years), with answers written the way a candidate would give them, code examples in Go, and senior-level follow-ups.

## Roadmap

| Part | Topic | Questions |
|---|---|---|
| 1 | [Backend Fundamentals](part-1-backend-fundamentals.md) | 8 |
| 2 | [HTTP & API Design](part-2-http-and-api-design.md) | 7 |
| 3 | [Real-World Backend Questions](part-3-real-world-backend-questions.md) | 5 |
| 4 | [Scenario-Based Questions](part-4-scenario-based-questions.md) | 10 |
| 5 | [Database Engineering](part-5-database-engineering.md) | 15 |
| 6 | [Caching & Redis](part-6-caching-and-redis.md) | 10 |
| 7 | [Backend Architecture & Design Patterns](part-7-backend-architecture-and-design-patterns.md) | 15 |
| 8 | [Distributed Systems](part-8-distributed-systems.md) | 15 |
| 9 | [Databases & Database Internals](part-9-database-internals.md) | 20 |
| 10 | [Messaging Systems & Event-Driven Architecture](part-10-messaging-and-event-driven-architecture.md) | 20 |
| 11 | [API Design & Backend Communication](part-11-api-design-and-backend-communication.md) | 20 |
| 12 | [Software Engineering, Testing & Code Quality](part-12-software-engineering-testing-and-code-quality.md) | 18 |
| 13 | [Application Security & Secure Backend Development](part-13-application-security.md) | 20 |
| 14 | [System Design & Architecture Interviews](part-14-system-design-and-architecture-interviews.md) | 18 |
| 15 | [Scalability, Reliability & High Availability](part-15-scalability-reliability-and-high-availability.md) | 20 |
| 16 | [DevOps, Cloud, Docker & Kubernetes](part-16-devops-cloud-docker-and-kubernetes.md) | 22 |
| 17 | [Observability, Monitoring & Incident Management](part-17-observability-monitoring-and-incident-management.md) | 21 |
| 18 | [Production Engineering & Troubleshooting](part-18-production-engineering-and-troubleshooting.md) | 18 |
| | **Total** | **282** |

For Go-specific questions, see the [Golang guide](../Golang/part-1-go-fundamentals.md).

---

# PART 1 — Backend Fundamentals

## 1. What happens when a user enters a URL in the browser?

**Interviewer:** Explain what happens from the moment a user enters a URL until the page is displayed.

**Answer:**

Several steps happen:

1. **DNS Resolution:** The browser resolves the domain name into an IP address.
2. **TCP Connection:** The browser establishes a TCP connection with the server.
3. **TLS Handshake:** If HTTPS is used, the client and server negotiate encryption.
4. **HTTP Request:** The browser sends an HTTP request.
5. **Load Balancer:** The request may pass through a load balancer that distributes traffic across backend instances.
6. **API Gateway / Reverse Proxy:** The request may pass through an API gateway that handles routing, authentication, and rate limiting.
7. **Application Server:** The backend processes the request.
8. **Database / Cache:** The application retrieves or modifies data.
9. **HTTP Response:** The backend returns a response.
10. **Browser Rendering:** The browser processes HTML, CSS, and JavaScript and displays the page.

**Senior-level follow-up:**

What is the difference between TCP and TLS?

- TCP provides reliable, ordered communication between two endpoints.
- TLS provides encryption, authentication, and integrity on top of a transport connection.
- HTTPS is HTTP communicated over TLS.

---

## 2. What is the difference between HTTP and HTTPS?

**Answer:**

HTTP is an application-layer protocol used for communication between clients and servers.

HTTPS is HTTP over TLS.

The main differences:

| HTTP | HTTPS |
|--------|--------|
| No transport encryption | Encrypted communication |
| Vulnerable to interception | Protects confidentiality |
| No TLS server authentication | Authenticates server using certificates |
| Usually port 80 | Usually port 443 |

HTTPS provides three important security properties:

- **Confidentiality:** Prevents unauthorized parties from reading traffic.
- **Integrity:** Detects modifications to traffic.
- **Authentication:** Verifies the server's identity.

**Follow-up: Can HTTPS prevent all attacks?**

No. HTTPS protects data in transit, but it doesn't prevent SQL injection, XSS, broken authorization, or compromised servers.

---

## 3. What is the difference between TCP and UDP?

**Answer:**

TCP and UDP are transport-layer protocols.

| TCP | UDP |
|--------|--------|
| Connection-oriented | Connectionless |
| Reliable delivery | No delivery guarantee |
| Preserves ordering | No ordering guarantee |
| Retransmission | No built-in retransmission |
| Flow and congestion control | No built-in equivalent |
| Higher protocol overhead | Lower protocol overhead |

**When would you use each?**

TCP:

- HTTP/1.1 and HTTP/2.
- Database connections.
- File transfers.
- gRPC over HTTP/2.

UDP:

- DNS (commonly).
- Real-time gaming.
- Voice and video streaming.
- QUIC, which powers HTTP/3.

**Senior-level follow-up: Why does HTTP/3 use UDP?**

HTTP/3 uses QUIC over UDP. QUIC implements reliability, congestion control, encryption, and independent streams at the transport layer, avoiding TCP's connection-level head-of-line blocking between streams.

---

## 4. What is DNS, and how does it work?

**Answer:**

DNS (Domain Name System) translates human-readable domain names into IP addresses.

For example:

`google.com → 142.x.x.x`

The typical resolution process:

1. Browser DNS cache.
2. Operating system DNS cache.
3. Configured recursive DNS resolver.
4. Root DNS server.
5. TLD DNS server.
6. Authoritative DNS server.
7. The resolved IP is returned and cached according to its TTL.

**Follow-up: What is DNS TTL?**

TTL (Time To Live) defines how long a DNS record can be cached before it should be refreshed.

**Follow-up: What happens if DNS goes down?**

Existing cached records may continue working until their TTL expires, but new resolutions can fail. DNS redundancy and multiple resolvers help reduce this risk.

---

## 5. What is the difference between a process and a thread?

**Answer:**

A process is an independent execution environment with its own virtual address space and resources.

A thread is an execution unit within a process. Multiple threads share the process's memory and resources.

| Process | Thread |
|--------|--------|
| Independent address space | Shares process memory |
| More expensive to create | Generally cheaper |
| Communication via IPC | Communication via shared memory |
| Stronger isolation | Requires synchronization |

**Follow-up: What is a race condition?**

A race condition happens when multiple execution units access shared state concurrently, and the result depends on the timing of their execution.

For example:

Two goroutines increment the same counter without synchronization.

This can cause lost updates.

Solutions include:

- Mutexes.
- Atomic operations.
- Channels.
- Avoiding shared mutable state.

---

## 6. What is the difference between synchronous and asynchronous processing?

**Answer:**

In synchronous processing, the caller waits for the operation to finish before continuing.

In asynchronous processing, the caller can continue without waiting for the operation to finish.

Example: Generating a large PDF report.

**Synchronous approach:**

1. Client sends a request.
2. Backend generates the PDF.
3. Backend waits until generation finishes.
4. Backend returns the PDF.

Problems:

- Long response times.
- Request timeouts.
- Higher resource consumption.
- Poor scalability under heavy workloads.

**Asynchronous approach:**

1. Client submits a report request.
2. Backend creates a job.
3. Backend pushes the job into a queue.
4. Backend immediately returns a job ID.
5. A worker processes the job.
6. Client checks the job status or receives a notification.

This improves responsiveness and allows independent scaling of workers.

---

## 7. What is the difference between concurrency and parallelism?

**Answer:**

Concurrency is the ability to manage multiple tasks that make progress during overlapping periods.

Parallelism is the actual simultaneous execution of multiple tasks.

Example:

- Concurrency: One CPU switches between multiple tasks.
- Parallelism: Multiple CPU cores execute different tasks simultaneously.

**Follow-up: Is concurrency always faster?**

No.

Concurrency introduces synchronization overhead, context switching, and coordination costs. It is particularly useful for I/O-bound workloads, while parallelism can improve CPU-bound workloads.

---

## 8. What is the difference between a reverse proxy and a forward proxy?

**Answer:**

A forward proxy acts on behalf of clients.

A reverse proxy acts on behalf of servers.

| Forward Proxy | Reverse Proxy |
|--------|--------|
| Represents clients | Represents backend servers |
| Hides client identity | Hides backend infrastructure |
| Controls outbound traffic | Controls inbound traffic |
| Used for filtering and access control | Used for routing, SSL termination, and load balancing |

Examples of reverse proxies include Nginx and HAProxy.

---

**Next:** [Part 2 — HTTP & API Design](part-2-http-and-api-design.md)
