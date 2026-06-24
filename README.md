# auction-service-expiration

Watches listing timers via a Redis-backed Bull queue. Publishes `ListingExpired` when time runs out.

**Tech:** TypeScript · Bull · Redis · NATS Streaming

## Events Published
- `ListingExpired`

## Events Consumed
- `ListingCreated`

## Environment Variables
| Variable | Description |
|---|---|
| `REDIS_HOST` | Redis server host |
| `NATS_URL` | NATS Streaming server URL |
| `NATS_CLUSTER_ID` | NATS cluster ID |
| `NATS_CLIENT_ID` | Unique client ID |

## Local Dev
See [auction-infra](../auction-infra/README.md).
