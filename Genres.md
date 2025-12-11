Songs and albums can be tagged with genres.

The relation between artists and genres is virtual: if an artist's song or album has a given genre, then this artist will be associated with that genre.

## Sourcing

When parsing genres from the embedded `genre` metadata tag, genres will be split using `;` or `,`. Locally-sourced genres are linked to the song, not the albums.

When retrieving external metadata for an album or a song, (and if [`useExternalProviderGenres` is set to true](https://github.com/Arthi-chaud/Meelo/wiki/Setup:-Settings)), we also query the external providers for genres.

## Shuffling songs from one genre

On both the web and mobile app, it is possible to play/shuffle songs from a given genre by clicking one of the genre buttons on the home page.