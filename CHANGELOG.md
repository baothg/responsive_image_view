## 0.0.2

* `ImageHub.seed` / `ResponsiveImageView.seed`: copy a local file into the
  cache as the untouched original for a `cacheKey` — later bucket and
  `showOriginalImage` requests need no url or download.
* `localSource` now seeds the `org` variant by copy in both modes; the
  caller's file is never moved or deleted by the pipeline.
* `DiskCache.adopt` renames only the cache's own temp files; files outside
  the cache directory are copied, leaving the source untouched.
* `deleteLocalOnLoad` (default `true`) opts out of the post-render delete
  of `localFile`/`localSource`.

## 0.0.1

* Initial release: responsive S/M/L buckets, disk cache, retries,
  progressive XS preview, SVG and original-image support, lazy url
  resolution.
