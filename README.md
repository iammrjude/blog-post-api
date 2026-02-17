# Week 4 Day 1

Mentors name: Mr Oladele Samuel

Frameworks for backend: Axum, Tokio

Express is an Axum

## Axum for Backend Development

Building a Basic Blog

1. Postgres [PostgreSQL]
2. Axum Framework
3. ORM
4. Tokio [An event-driven, non-blocking I/O platform for writing asynchronous I/O backed applications.]
5. Serde
6. Serde JSON
7. UUID
8. Date
9. Chrono
10. Workspace

ORM

- SeaORM
- SQLx [it is a popular database toolkit but not an ORM]
- Diesel ORM

Entities

- Post
- Author
- Comment
- Likes

Post

- Id
- Title
- Image
- Content
- Description
- Created At
- Category Id
- Updated Id
- Author Id
- Comment Allowed Boolean

Author

- id
- Author Name

Comment

- id

### Tokio

<https://crates.io/crates/tokio>

<https://docs.rs/tokio/latest/tokio/>

A runtime for writing reliable network applications without compromising speed.

Tokio is an event-driven, non-blocking I/O platform for writing asynchronous applications with the Rust programming language. At a high level, it provides a few major components:

Tools for working with asynchronous tasks, including synchronization primitives and channels and timeouts, sleeps, and intervals.
APIs for performing asynchronous I/O, including TCP and UDP sockets, filesystem operations, and process and signal management.
A runtime for executing asynchronous code, including a task scheduler, an I/O driver backed by the operating system’s event queue (epoll, kqueue, IOCP, etc…), and a high performance timer.

### Axum

Axum is a high-performance, ergonomic web application framework for Rust designed by the Tokio team to leverage the Tokio asynchronous runtime. It emphasizes developer experience, using Rust's type system to handle HTTP requests/responses, while relying on Tower for modular, middleware-driven functionality.

<https://crates.io/crates/axum>

<https://docs.rs/axum/latest/axum>
