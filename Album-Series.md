Albums can be linked together through _Series_. Examples of Series include:

- [Global Underground](https://musicbrainz.org/series/db3d1739-ad49-41b6-8da3-9f64894c9eef)
- [DJ-Kicks](https://musicbrainz.org/series/151923a7-d063-4b64-9b66-13d0813182ea)
- [Hôtel Costes](https://musicbrainz.org/series/28f1d8de-4d24-4989-98c7-0fd223a620bf)

## Sourcing

Series can be sourced from embedded metadata and MusicBrainz

Meelo looks for the following metadata:

- `Series`: The name of the series
- `SeriesIndex`: The index of the album in the series
- `SeriesMbid`: The MBID of the series

## UI

On both the web and mobile apps, the user can access the list of known series using the tab bar or the 'Browse' page.
From this page, the user can access the list of albums in a selected series

If an album belongs to a series, and said series has more than one album, the album's page will list the other albums in the series