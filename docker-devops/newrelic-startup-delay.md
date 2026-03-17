# New Relic adds ~10s initialization delay — deploy scripts must account for it

When New Relic is loaded via `-r newrelic`, it connects to the collector before the app is fully instrumented. This takes 8-10 seconds. If your deploy script's health check fires before New Relic finishes connecting, the health check can fail even though the app is running fine.

## What happened

Deploy script slept 8 seconds then checked `/health`. New Relic took ~10 seconds to connect. Health check fired during initialization window, got no response, triggered rollback. App was actually healthy.

## Timeline from logs

```
16:00:07 — New Relic agent starting
16:00:14 — Server running on port 3001  ← app ready
16:00:16 — New Relic connected          ← NR ready (~9s after start)
16:00:27 — First successful health check
```

## The fix

Increase the sleep before health check attempts to give New Relic time to initialize:

```bash
# Before
sleep 8

# After  
sleep 20  # Give app time to start and New Relic to initialize
```

## General rule

When profiling deploy startup time, account for all instrumentation layers — not just your application code. APM agents, OpenTelemetry collectors, and similar tools add meaningful initialization overhead.
