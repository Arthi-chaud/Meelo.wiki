Meelo supports both plain and synced lyrics, and automatically extracts them from local metadata or external metadata providers.

## Accessing Lyrics

On the web and mobile apps, lyrics can be viewed in two places:

- The song's page (accessible using the context menu)
- In the lyrics tab of the player

![synced](https://github.com/user-attachments/assets/f063ea0f-faf2-4920-ba4f-0a3a359042eb)
<img width="500" src="https://github.com/user-attachments/assets/5a14e769-f366-41dd-a4ea-f2eb127fc6b2" />

**Note**: When the currently playing track is a video, the player will not use synced lyrics as there is a risk that the synchronisation is off.

## Sourcing from Local Metadata

Meelo looks for lyrics in different places (ordered by priority):

- Embedded metadata
- `.lrc` file in the same name as the media file, in the same folder.
   - E.g. if the media file is `My.m4a`, the lyrics file should be named `My.lrc`

Meelo can parse synced lyrics that use the [LRC format](https://en.wikipedia.org/wiki/LRC_(file_format)). If the lyrics are not formatted using LRC, the lyrics will be parsed as plain lyrics.
