# npm overrides forces a safe version of a transitive dependency

When a vulnerability exists in a transitive dependency (a dependency of a dependency), you can't fix it by updating your direct dependencies. `npm overrides` lets you force a specific version across the entire dependency tree.

## Use case

`@mailchimp/mailchimp_marketing` depends on `superagent@3.8.1` which depends on `formidable@1.2.6` — a version with a critical arbitrary file upload vulnerability (CVE-2022-29622). Mailchimp hadn't shipped an update.

## The fix

Add an `overrides` field to `package.json`:

```json
{
  "overrides": {
    "formidable": "^3.5.4"
  }
}
```

Then run `npm install`. npm will force all packages in the tree to use `formidable@3.5.4` regardless of what their own dependency specs say.

## Verify

```bash
npm ls formidable
# Should show 3.5.4 everywhere in the tree
```

## Note

This is an npm v8+ feature. Yarn has a similar `resolutions` field. This is a temporary fix — the right long-term solution is for the upstream package to update their dependencies.
