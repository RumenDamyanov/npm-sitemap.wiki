# ✅ Validation

Validation runs when the sitemap is created with `validate: true`. A failing `add()` or `addItem()` throws an `Error`. The message names the fields that failed.

```typescript
const sitemap = new Sitemap({ validate: true, baseUrl: 'https://example.com' });

try {
  sitemap.add('not a url');
} catch (error) {
  console.error(error instanceof Error ? error.message : error);
}
```

`ValidationError` is the object shape returned by `DataValidator`. It is not a class, so `instanceof ValidationError` does not work.

`DataValidator`, `isValidUrl`, `normalizeUrl`, and `resolveUrl` are exported for checks you want to run yourself.
