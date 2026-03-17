# React 19 changed useRef to return RefObject<T | null>

In React 19, `useRef<T>()` returns `RefObject<T | null>` instead of `RefObject<T>`. This is a breaking change for TypeScript prop types that accept refs.

## The error

```
Type 'RefObject<HTMLInputElement | null>' is not assignable to type 'RefObject<HTMLInputElement>'.
  Type 'HTMLInputElement | null' is not assignable to type 'HTMLInputElement'.
    Type 'null' is not assignable to type 'HTMLInputElement'.
```

## Before (React 18)

```typescript
interface Props {
  inputRef: React.RefObject<HTMLInputElement>;
}
```

## After (React 19)

```typescript
interface Props {
  inputRef: React.RefObject<HTMLInputElement | null>;
}
```

## Why React made this change

React 19 made the `null` explicit to better reflect reality — a ref starts as `null` before the component mounts and becomes `null` again after it unmounts. The previous typing was technically incorrect.

## Rule

When upgrading to React 19, update all `RefObject<T>` prop types to `RefObject<T | null>`.
