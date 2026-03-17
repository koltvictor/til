# Third-party APIs don't belong in health checks

A health check should answer one question: **is my application able to serve requests?**

If your health check calls an external API — Shopify, Stripe, Mailchimp, anything — you've made your uptime dependent on someone else's reliability. When their API slows down or rate-limits you, your health check degrades, your Apdex score drops, and your monitoring screams at you for a problem that isn't yours.

## What happened

A health check was calling `shopifyAdminProductService.getAllAdminProductsFromShopify(1)` on every ping. UptimeRobot checks every 5 minutes. Each check was making a live Shopify API call averaging 249ms. Apdex dropped from 0.99 to 0.76.

## The fix

```javascript
// Before — external dependency in health check
const getOverallHealth = async () => {
  const [db, redis, shopify] = await Promise.all([
    checkDatabaseHealth(),
    checkRedisHealth(),
    checkShopifyHealth(), // ❌ don't do this
  ]);
};

// After — only check what you own
const getOverallHealth = async () => {
  const [db, redis] = await Promise.all([
    checkDatabaseHealth(),
    checkRedisHealth(),
  ]);
};
```

## Rule

Health checks verify **your infrastructure**: database, cache, message queue. External services are monitored separately via their own status pages or synthetic monitors.
