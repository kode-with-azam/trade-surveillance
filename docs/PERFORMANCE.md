# Performance

## Machine
CPU: Intel Core i3-8100 | RAM: 16 GB | OS: Windows 10 Home | Docker: 2 CPUs, 8 GB memory
Versions: Java 21, Spring Boot 4.1.2, Kafka 4.0, run with Docker Compose (full profile)

## API (k6, load/api-load.js, rate limit raised to 1000/s)
| Virtual users | Requests/s | p50 | p95 | p99 | Error rate |
| --- | --- | --- | --- | --- | --- |
| 50 | 90 | 35 ms | 293 ms | 875 ms | 0.00% |

## Stream (simulator, 3 minutes each)
| Events/s | Max consumer lag | Detection latency p95 | Kept up? |
| --- | --- | --- | --- |
| 500 | 385 | 1,502 ms | Yes: lag stayed small and steady |
| 2,000 | 19,966 | 758 ms | No: the lag grew because the CPU was saturated |
| 5,000 | 235,483 | 836 ms | No |
| 10,000 | 550,053 | 1,717 ms | No |

Detection latency is measured on the alerts that were produced during the run. When the lag keeps growing, events still waiting in the topic are not in that number, so above 500 events/s the lag column is the one that tells the story.

## First bottleneck
The detection-service, a single Kafka Streams instance. From 2,000 events/s its consumer lag on `orders.events` grew for the whole run instead of levelling off, while the simulator kept producing at the target rate. The stream application could not process events as fast as they arrived. The API was not the limit: it served 90 requests/s at 0% errors in the same setup. `docker stats` showed the stack using all of Docker's 2 CPUs during this run, with the detection-service the largest consumer: Kafka, the databases and the services were competing for the same two cores.

## What I would do next
- Run more detection-service instances on a machine with more cores. Kafka Streams spreads the 6 partitions of `orders.events` across them, so up to 6 instances add throughput with no code change; on this laptop's 2 Docker CPUs they would only compete for the same cores.
- Batch the producer's sends (`linger.ms`, `batch.size`) to cut per-message overhead.
- Tune `commit.interval.ms` and the state-store caching to reduce writes to the changelog topics.
- Repeat the test on a machine that isn't also running Kafka, the databases and the load generator, so the numbers measure the application, not the laptop.