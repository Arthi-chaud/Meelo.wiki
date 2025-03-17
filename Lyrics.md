Meelo supports both plain and synced lyrics. It will look for lyrics in 3 different ways

- Embedded Metadata
- `.lrc` files
  - For example, if your file is `01 My song.m4a`, Meelo will look for `01 My song.lrc`.
- External Providers (see [here](https://github.com/Arthi-chaud/Meelo/wiki/Setup:-Providers#providers-properties-and-features))

For both the embedded metadata and `.lrc`, Meelo will try to parse the file as if it followed the [LRC format](https://en.wikipedia.org/wiki/LRC_(file_format)). In case of failure, Meelo will consider the lyrics to be plain (not synced) and save them anyway.
