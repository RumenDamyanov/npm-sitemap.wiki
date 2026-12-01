# ⚡ Quick Start

`add()` takes the URL first, then lastmod, priority, and changefreq. Extra fields go on `addItem()`.

```typescript
import { Sitemap } from '@rumenx/sitemap';

const sitemap = new Sitemap();

sitemap
  .add('https://example.com/')
  .add('https://example.com/about', new Date(), 0.8, 'monthly')
  .addItem({
    loc: 'https://example.com/products',
    lastmod: '2023-12-01',
    changefreq: 'weekly',
    priority: 0.9,
  });

console.log(sitemap.toXML());
```

A relative `loc` is resolved when the sitemap was created with `baseUrl`.

See [Formats](Formats) for `render()`.
