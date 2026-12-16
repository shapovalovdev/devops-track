# Interview Questions — Pack 03

Representative technical screening questions for Junior+/Middle DevOps and SRE positions.

1. How does a goroutine differ from an OS thread? What is a goroutine leak and how do you find one?
2. Why is `select` needed? How do you shut a goroutine down correctly (a done channel, context)?
3. What is an interface in Go and why is its implementation implicit? When is the empty interface justified?
4. How would you scale a service from one server to millions of users? Which bottlenecks appear at each step?
5. Write-through vs write-back cache: which do you choose for which data, and why?
6. How does sharding differ from replication? How do you pick a shard key, and what breaks during rebalancing?
7. Design a rate limiter: token bucket vs leaky bucket, and where do you keep the counters across several instances?
