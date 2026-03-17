# prefersReducedMotion inside .map() calls matchMedia on every render

Calling `window.matchMedia("(prefers-reduced-motion: reduce)")` inside a `.map()` is an expensive mistake — it queries the browser's media engine on every render, for every item in the list.

## The bug

```tsx
{items.map((item) => {
  // ❌ Called on every render, for every item
  const prefersReducedMotion = window.matchMedia(
    "(prefers-reduced-motion: reduce)"
  ).matches;

  return (
    <motion.div
      animate={prefersReducedMotion ? {} : { opacity: 1 }}
    >
      {item}
    </motion.div>
  );
})}
```

## The fix

Hoist to module level — evaluated once when the module loads, never again:

```tsx
// ✅ Module level — evaluated once
const prefersReducedMotion =
  typeof window !== "undefined"
    ? window.matchMedia("(prefers-reduced-motion: reduce)").matches
    : false;

// Then use freely inside .map()
{items.map((item) => (
  <motion.div animate={prefersReducedMotion ? {} : { opacity: 1 }}>
    {item}
  </motion.div>
))}
```

## Note

The `typeof window !== "undefined"` guard is needed for SSR environments where `window` doesn't exist. Even in a pure CSR app it's good practice.
