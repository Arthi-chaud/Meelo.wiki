Songs and albums can be tagged with genres.

The relation between artists and genres is virtual: if an artist's song or album has a given genre, then this artist will be associated with that genre.

## Local metadata

When parsing genres from the `genre` metadata tag, genres will be split using `;` or `,`.

Locally-sourced genres are linked to the song, not the albums.

## External providers

When retrieving external metadata for an album or a song, (and if [`useExternalProviderGenres` is set to true](https://github.com/Arthi-chaud/Meelo/wiki/Setup:-Settings)), we also query the external providers for genres.