# Week 4

## DAY 1

Mentors name: Mr Oladele Samuel

Frameworks for backend: Axum, Tokio

Express is an Axum

### Axum for Backend Development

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

## DAY 2

Note: Understand Webhook

On Day 2 we used `tracing` <https://crates.io/crates/tracing> and `tracing-subscriber` <https://crates.io/crates/tracing-subscriber>

`tracing` creates what the subscriber will subscribe to. and this is done on another thread. multi-threading.

We will use the `tracing` instead of `println!` and `tracing` is more ideal for production level programs.

Tracing is use for logging in production. Use it instead of `printLn!`

Example: `tracing::info!` `tracing::error!`. This is similar to how we use `Logger` in nestjs: `import {Injectable, Logger} from '@nestjs/common';`. `this.logger.debug(`${hash}: ${router.name} [DECODED]`)`

Learn how use the crate `secrecy` to handle environment variables

Implement with sqlx

Create models. Split into: Route, handlers and services
We should not manage everything in the handler we should break the handler down into services.
Then we should have models.

Model the Author

## DAY 3

ORM - Object Relational Mapping

DTO - DTO (Data Transfer Object) is a simple object used to encapsulate and carry data between the client and the server, or between different layers of an application. It acts as an API contract, ensuring that only the necessary and non-sensitive data is transferred, and has no business logic of its own.

Add SQLx package: `cargo add sqlx`

Install SQLx CLI: `cargo install sqlx-cli`

```bash
$ sqlx --version
sqlx-cli 0.8.6
```

### Docker

```bash
docker run -d \
  --name postgres-db \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DB=axum_server \
  -p 5432:5432 \
  -v postgres-data:/var/lib/postgresql/data \
  postgres:16
```

### Connection String

`postgres://postgres:password@localhost:5432/axum_server`

`postgres://postgres:12345@localhost:5432/axum_server`

Next we need to run a migration:

Even though we might have created the struct which is like the object that is the model or entity, we still need to run an SQL command / syntax that will match the type of the model/entity. This command we will run is the  migration.

Next we create the model / entity:

- A model for Blog Post named `Post`. It is a struct.
- Another Model / Entity for Author which is a struct.

Create a migration for authors and post named `authorPost.sql`

Run the command: `sqlx migrate add authorPost`

Then run the command: `sqlx migrate run`

Inside the `authorPost.sql` we have a table for `authors` and a table for `posts`

Connect to database using psql: `psql -h localhost -p 5432 -U postgres -d axum_server` or `psql postgresql://postgres:password@localhost:5432/axum_server` or `psql postgresql://postgres:12345@localhost:5432/axum_server`

Display all the tables in the database: `\dt`

See the data contained inside a table: `SELECT * FROM table_name;`

Example: `SELECT * FROM authors;`
