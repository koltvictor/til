# .gitignore exception ordering — last matching rule wins

`.gitignore` processes rules top to bottom. The **last matching rule** for a given file wins. This means exceptions (`!`) must come **after** the wildcard they're overriding, not before.

## The bug

```gitignore
# ❌ Wrong order — .env* comes after the exception, overrides it
!.env.example   ← exception
!.env.vault     ← exception
.env*           ← wildcard — this wins, ignores .env.example anyway
```

## The fix

```gitignore
# ✅ Correct order — exceptions come after the wildcard
.env*           ← wildcard
!.env.example   ← exception — this wins now
!.env.vault     ← exception — this wins now
```

## Why this matters

If your `.env.example` is gitignored, new developers cloning the repo won't know what environment variables are needed. The file needs to be tracked.

## Verification

```bash
git check-ignore -v .env.example
# If this outputs a line, the file is being ignored
# If no output, the file will be tracked
```
