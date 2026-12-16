# Theory — Pack 03: Go and System Design

1. Go: variables and types, slices and maps (and their internals), structs and methods
2. Interfaces: implicit implementation, composition over inheritance, the empty interface
3. Goroutines and channels: the CSP model, `select`, worker pools, the race detector (`go test -race`)
4. Errors and style: `if err != nil`, error wrapping, `defer`, where a panic is appropriate and where an error is
5. System Design (HLD): QPS and load estimation, load balancing, caching and invalidation, sharding, replication and consensus, message queues
6. Low Level Design (LLD): SOLID, basic patterns (Strategy, Factory, Observer), machine coding: rate limiter, circuit breaker, thread pools
7. Connection to the stand: Prometheus, Kubernetes, Terraform, and Helm are written in Go, so their source can now be read
