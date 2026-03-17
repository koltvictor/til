# Cache-Control: no-store on HTML breaks back/forward cache

The browser's back/forward cache (bfcache) saves a complete snapshot of a page so navigating back is instant. Pages with `Cache-Control: no-store` on their HTML response are ineligible for bfcache.

## The symptom

Lighthouse flags "Avoid serving pages that are not eligible for bfcache" with the reason: `Cache-Control: no-store` header present.

## Why it happens

Some hosting platforms (e.g. Render) set `Cache-Control: no-store` on all HTML responses by default to prevent stale deployments from being cached. This is intentional on their part but has the side effect of disabling bfcache.

## Is it fixable?

It depends. If the header is set by your platform's infrastructure (nginx, CDN, hosting provider), you may not be able to override it without changing your deployment configuration or switching providers.

If you control the header, the fix is to not set `no-store` on HTML and instead use versioned asset filenames (which Vite does automatically via content hashing) to bust caches on deploy.

## Impact

bfcache failures affect the "Back/Forward Cache" audit in Lighthouse but don't directly affect your core performance scores (LCP, FCP, TBT). The practical impact is slower back-navigation for users — not a critical issue but worth being aware of.
