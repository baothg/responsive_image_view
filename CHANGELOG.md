## 0.1.2

* `ResponsiveImageView.isCached(cacheKey)` — static wrapper for the read-only cache check.

## 0.1.1

* `seed()` no longer waits for running jobs — writes are atomic, so a stalled download can't block it.
* `ImageHub.isCached` / `ResponsiveImageView.isCached(cacheKey)`: read-only cache check (org/svg).
* `localFile` dartdoc now matches the keep-by-default behavior.

## 0.1.0

* **Breaking**: `deleteLocalOnLoad` now defaults to `false` — caller files are kept. Pass `deleteLocalOnLoad: true` to keep the old behavior.
* `configure(cacheDirectory:)` for a purge-safe cache location (e.g. application support); `cacheMaxAge`/`cacheMaxBytes` still bound it.
* Only permanent failures (`ImageNotFoundException`, `CorruptImageException`, `ImageTooLargeException`, `UnsupportedImageException`) are remembered — transient errors retry on the next request.
* `seed()` waits for a running job of the same key instead of racing it.
* GitHub Actions: `flutter analyze lib test` + `flutter test` on push/PR.

## 0.0.3

* `DiskCache.put` writes through a unique temp file per write (concurrent puts could corrupt or fail a rename).
* `seed()` clears recorded failures for its key on success.
* example: `sdk: ^3.12.2` so root `flutter pub get` works on Dart 3.12.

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
