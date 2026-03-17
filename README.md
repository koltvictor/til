# TIL — Today I Learned

Short, focused notes on things I've learned. Inspired by [jbranchaud/til](https://github.com/jbranchaud/til).

No fluff. No tutorials. Just the thing I learned and why it matters.

---

## Categories

- [Docker & DevOps](#docker--devops)
- [Git & Security](#git--security)
- [Node.js & npm](#nodejs--npm)
- [React & TypeScript](#react--typescript)
- [SEO & Performance](#seo--performance)

---

## Docker & DevOps

- [Third-party APIs don't belong in health checks](docker-devops/health-checks-no-third-party.md)
- [Use pg_isready instead of TCP checks for Postgres startup](docker-devops/pg-isready-vs-tcp.md)
- [New Relic adds ~10s initialization delay — deploy scripts must account for it](docker-devops/newrelic-startup-delay.md)

## Git & Security

- [git filter-repo is the correct way to remove files from history](git-security/git-filter-repo.md)
- [npm overrides forces a safe version of a transitive dependency](git-security/npm-overrides-transitive-deps.md)

## Node.js & npm

- [.gitignore exception ordering — last matching rule wins](nodejs-npm/gitignore-exception-ordering.md)

## React & TypeScript

- [React 19 changed useRef to return RefObject T or null](react-typescript/react-19-useref-null.md)
- [prefersReducedMotion inside .map() calls matchMedia on every render](react-typescript/prefers-reduced-motion-placement.md)

## SEO & Performance

- [A health check hitting an external API will tank your Apdex score](seo-performance/health-check-apdex.md)
- [Cache-Control no-store on HTML breaks back/forward cache](seo-performance/cache-control-bfcache.md)

---

## Format

Each entry is a single markdown file. Title is the thing learned. Body is why it matters and a minimal example.

---

*Updated as I go.*
