<div align="center">

**Computer Science @ Warsaw University of Technology**

**C++ · C · TypeScript · Systems Programming · Open Source**

</div>

## About

I'm a second-year Computer Science student at Warsaw University of Technology. I'm interested in distributed systems, performance engineering, networking, and developer tools.

I write C++ for simulation and algorithmic problems, C for Linux systems programming, and TypeScript for backend services and open-source contributions.

Outside of university, I contribute to WebdriverIO and work on tools for benchmarking and simulating services under load.

## Projects

### [ScaleBench](https://github.com/ML642/ScaleBench)

A C++20 discrete-event simulator and HTTP benchmarking tool.

I started this project to explore how services behave under different workloads and how simulated performance compares with measurements from running containers.

- Discrete-event simulation with virtual time, workload generation, and round-robin load balancing
- Concurrent HTTP requests using the libcurl multi interface
- Docker container lifecycle management using POSIX process APIs
- Throughput, P95/P99 latency, and request failure measurements
- Automated tests with GoogleTest and CTest

`C++20` `Linux` `POSIX` `libcurl` `Docker` `CMake` `GoogleTest`

### [Movie Reservation System](https://github.com/ML642/movie-reservation)

A microservice-based reservation system. The main engineering challenge was handling concurrent requests for the same seat while keeping reservation data consistent across services.

- Transactional seat allocation using PostgreSQL
- Asynchronous communication through RabbitMQ with publisher confirms and consumer acknowledgements
- HTTP gateway, authentication, and Redis caching

`TypeScript` `Node.js` `PostgreSQL` `RabbitMQ` `Redis` `Docker`

### [MAPA](https://github.com/ML642/Mapa)

An event discovery platform for Warsaw with an interactive map, marker clustering, search, and filtering.

[Live demo](https://frontend-ecru-alpha-77d5ceb795.vercel.app/) · [Source code](https://github.com/ML642/Mapa)

`TypeScript` `React` `Node.js` `MongoDB` `Redis` `Mapbox GL`

## Open Source

### [WebdriverIO](https://github.com/webdriverio/webdriverio)

**[19 merged pull requests](https://github.com/webdriverio/webdriverio/pulls?q=is%3Apr+is%3Amerged+author%3AML642)**

Most of my contributions involve browser automation internals, networking, asynchronous execution, and regression testing.

| Pull request | Contribution |
| --- | --- |
| [#15621](https://github.com/webdriverio/webdriverio/pull/15621) | Replaced a `Map` with a `WeakMap` to prevent closed browser instances from being retained in memory. |
| [#15617](https://github.com/webdriverio/webdriverio/pull/15617) | Added bounded retries and request timeouts to prevent an unresponsive log collector from blocking test runner shutdown. |
| [#15516](https://github.com/webdriverio/webdriverio/pull/15516) | Fixed IPv6 address serialization in WebDriver BiDi WebSocket URLs during DNS fallback. |

### [cpp-httplib](https://github.com/yhirose/cpp-httplib)

[**#2755**](https://github.com/yhirose/cpp-httplib/pull/2755) · Updated HTTP reason phrases and the MP3 MIME type to match RFC 9110 and RFC 3003, along with the corresponding tests and documentation.

## Systems Programming

My operating systems coursework involves writing C programs on Linux using POSIX APIs.

- Process creation, signal handling, and inter-process communication
- Multithreading with pthreads, mutexes, semaphores, and read-write locks
- Memory-mapped files, shared memory, pipes, and FIFOs

## Algorithms

I practice competitive programming in C++, with a particular interest in graph algorithms, dynamic programming, and combinatorial optimization.

[Algorithm solutions](https://github.com/ML642/neetcode-submissions)

## Technologies

| Area | Technologies |
| --- | --- |
| Languages | C++, C, TypeScript, JavaScript, C#, SQL |
| Systems | Linux, POSIX, Pthreads, CMake, libcurl |
| Backend | Node.js, NestJS, Express, REST, WebSockets |
| Data | PostgreSQL, MongoDB, Redis, RabbitMQ |
| Frontend | React, Vite, TanStack Query |
| Infrastructure | Docker, GitHub Actions, Google Cloud |
| Testing | GoogleTest, CTest, Jest, WebdriverIO |
