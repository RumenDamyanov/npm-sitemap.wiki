# 📄 Formats

`render()` accepts `xml`, `txt`, `html`, `google-news`, `rss`, and `ror-rdf`. The default is `xml`. `toXML()` always writes the XML sitemap.

```typescript
const xml = sitemap.toXML();
const text = sitemap.render('txt');
const page = sitemap.render('html');
```

Images, videos, translations, and `googlenews` are fields on the item you pass to `addItem()`. They are not a second argument to `add()`.

```typescript
sitemap.addItem({
  loc: 'https://example.com/news/breaking-news',
  googlenews: {
    sitename: 'Example News',
    language: 'en',
    publication_date: new Date(),
    title: 'Breaking: Amazing Discovery Made',
  },
});
```
