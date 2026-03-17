# A health check hitting an external API will tank your Apdex score

Apdex (Application Performance Index) measures user satisfaction based on response times. If your health check endpoint is slow, it drags your Apdex score down — even if all your real user-facing endpoints are fast.

## What happened

UptimeRobot was pinging `/health` every 5 minutes. The health check was calling the Shopify API on every request. Shopify started rate-limiting the dev store. Each health check took 249ms instead of the usual <15ms. Apdex dropped from 0.99 to 0.76.

## New Relic breakdown

```
Category    Segment                      % Time   Avg Time
External    kolts-table-dev.myshopify    83.84%   249ms   ← culprit
Controller  HEAD /health/health           3.96%   11.5ms
Database    Redis ping                    2.19%   6.5ms
```

## The fix

Remove external API calls from health checks entirely. Health checks should only verify internal infrastructure.

## Apdex thresholds (New Relic defaults)

| Score     | Status      |
| --------- | ----------- |
| 0.94–1.0  | Excellent   |
| 0.85–0.93 | Good        |
| 0.70–0.84 | Fair        |
| <0.70     | Poor        |

After removing Shopify from the health check, response time dropped from 249ms to 8ms and Apdex recovered to 0.97+.
