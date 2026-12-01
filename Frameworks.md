# 🧩 Frameworks

The package does not ship a framework plugin. Return `toXML()` from a route.

## 🚂 Express

```typescript
import express from 'express';
import { Sitemap } from '@rumenx/sitemap';

const app = express();

app.get('/sitemap.xml', (_req, res) => {
  const sitemap = new Sitemap({ baseUrl: 'https://example.com' });
  sitemap.add('/').add('/about');
  res.type('application/xml').send(sitemap.toXML());
});
```

## ▲ Next.js

```typescript
import type { NextApiRequest, NextApiResponse } from 'next';
import { Sitemap } from '@rumenx/sitemap';

export default function handler(_req: NextApiRequest, res: NextApiResponse) {
  const sitemap = new Sitemap({ baseUrl: 'https://example.com' });
  sitemap.add('/').add('/about');
  res.setHeader('Content-Type', 'application/xml');
  res.status(200).send(sitemap.toXML());
}
```
