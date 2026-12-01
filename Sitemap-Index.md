# 🗂️ Sitemap index

`SitemapIndex` lists other sitemap files. It does not list page URLs.

```typescript
import { SitemapIndex } from '@rumenx/sitemap';

const index = new SitemapIndex();

index
  .addSitemap('https://example.com/sitemap-pages.xml', new Date())
  .addSitemap('https://example.com/sitemap-posts.xml');

console.log(index.toXML());
```

`addSitemaps()` takes an array of `{ loc, lastmod }` objects.
