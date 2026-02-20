Meelo can use external providers to retrieve additional metadata.

The following table lists the supported providers, their settings, and the metadata Meelo gets from them


| Provider Name | Settings key           | Settings properties                                                                      | Artist Description | Artist Illustration | Album Description | Album Rating | Song Description | Song Lyrics | Release Identification | Album Genres | Album Labels |
|---------------|---------------|--------------------------------------------------------------------------------------------|--------------------|---------------------|-------------------|--------------|------------------|-------------|------------------------|--------------|--------------|
| Genius        | `genius`      | `apiKey`: Access Token, you can get it [here](https://genius.com/api-clients)              | x                  | x                   | x                 |              | x                | Plain           |                        |              | |
| MusicBrainz   | `musicbrainz` | None                                                                                       |                    |                     |                   |              |                  |             |                        | x            | x |
| AllMusic      | `allmusic`    | None                                                                                       |                    |                     | x                 | x            |                  |             |                        |              |  |
| MetaCritic    | `metacritic`  | None                                                                                       |                    |                     | x                 | x            |                  |             |                        |              | | 
| Wikipedia     | `wikipedia`   | None                                                                                       | x                  |                     | x                 |              | x                |             |                        |              | |
| Discogs       | `discogs`     | `apiKey`: Access Token, you can get it [here](https://www.discogs.com/settings/developers) | x                  | x                   |                   |              |                  |             | x                      | x            | |
| LRCLib       | `lrclib`     | None      |                  |                     |                   |              |                 | Synced            |                       |             | |

## Matching

Most of the metadata is mainly retrieved using names (e.g. artist's name, album's name, etc.). 
In the case of songs/tracks, if the MusicBrainz provider is enabled, Meelo may use the AcoustID to match entities.