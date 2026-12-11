# Todo — Go Backend Practice

An unfinished educational scaffold for a task-management backend in Go.

**Status: work in progress.** Task operations are declared in interfaces and routes, but their implementations are not complete. A working API and a verified startup procedure are still to be completed.

## Present in the repository

- Application entry point and startup/shutdown wiring in [`todo/internal/app`](todo/internal/app/app.go).
- Environment-based configuration definitions in [`todo/config`](todo/config/config.go).
- Gin router setup and task route declarations in [`todo/internal/transport/rest`](todo/internal/transport/rest).
- PostgreSQL connection code, repository and service interfaces in [`todo/internal`](todo/internal).
- A logging wrapper in [`todo/pkg/logger`](todo/pkg/logger).

The Go module is located in [`todo/`](todo), with its entry point in [`todo/cmd/main.go`](todo/cmd/main.go).

## Remaining work

1. Complete the task model and CRUD implementations across the repository, service and HTTP layers.
2. Resolve package and database integration issues so the application builds and starts.
3. Add the database schema, example settings and reproducible local/Docker startup instructions.
4. Add behavioral tests, CI and API documentation for the implemented operations.

This repository records an early learning project; the current code has no automated tests or CI configuration.
