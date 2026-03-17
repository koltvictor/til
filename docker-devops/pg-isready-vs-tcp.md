# Use pg_isready instead of TCP checks for Postgres startup

When waiting for Postgres to be ready in Docker, `nc -z` (TCP check) isn't enough. The port can be open before Postgres is actually accepting queries.

## The problem

```bash
# ❌ TCP check — port is open but Postgres isn't ready yet
until nc -z db 5432; do
  sleep 1
done
# Backend starts, immediately hits ECONNREFUSED on first query
```

## The fix

```bash
# ✅ pg_isready — checks that Postgres is actually accepting connections
until pg_isready -h db -p 5432 -U recipe_user; do
  echo "PostgreSQL is unavailable - sleeping"
  sleep 1
done
```

## Why it works

`pg_isready` is a Postgres utility that sends a connection check and waits for a valid response from the postmaster. It distinguishes between "port is open" and "database is ready to accept queries."

## Requirement

`pg_isready` requires `postgresql-client` to be installed in your Docker image:

```dockerfile
RUN apk add --no-cache postgresql-client
```
