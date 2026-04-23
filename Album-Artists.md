## Description

An album artist is an artist whose name is used to release an album under.

For example: The album artist of [_Hotel Costes 5_](https://www.discogs.com/master/141602) is _Stephane Pompougnac_. 

## Support

**Before v3.11.0**, albums could have zero or one album artist. If an album does not have an album artist, it will be considered as a compilation album.

If the `compilation` tag is set in the embedded metadata, the `albumArtist` metadata will be ignored, the album will not have any album artist, and thus will be considered as a compilation album.

**Starting from v3.11.0**, albums can have more than one album artist. For example, [_Challengers_](https://www.discogs.com/master/3642009) has two album artists: _Trent Reznor_ & _Atticus Ross_.

In the embedded metadata, album artists should be separated using semicolons. For example, for _Challengers_, the `albumArtists` field should be `Trent Reznor;Atticus Ross`.

