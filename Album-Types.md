It is possible to categorise and filter albums by _type_

## Available Types

Meelo supports the following album types:

- Studio Recording
  - What we would usually call *Albums*
- Live Recording
- Compilation
- Single
- EP
  - A Single with many tracks or a mini-album
- Soundtrack
- Remix Album
  - Mainly contain remixes of songs by a single artist. Too large to be a single or an EP.
- Video Album
  - Contain video tracks
- DJ-Mix

## Automated Type Detection

### Using the Album's Name

Meelo can automatically detect the type of albums based on their name.

The detection algorithm is quite naive and leverages commonly-used keyword. For example:

- `Live in Paris` would be detected as a Live album
- `The Video Collection` would be detected as a Video album
- `The Singles Collection` and `Greatest Hits` would be detected as Compilation albums
- `Jump - Single` would be detected as a Single
- `Good Girl Gone Bad (The Remixes)` would be detected as a Remix album
- `Chaotic - EP` would be detected as an EP

You can find the code for the detection algorithm [here](https://github.com/Arthi-chaud/Meelo/blob/9ea445d4caff11fbe07ef7e0930e5a1fca84f121/server/src/parser/parser.service.ts#L485).


If the algorithm fails to find relevant keywords, it sets the album as a Studio album.

### Using Providers

In addition to the algorithm presented above, Meelo can external providers to resolve the type of an album.
If (and only if) the algorithm identified the album as a Studio or Live album (see issue #1089), Meelo will use the external providers to verify the album's type (and set it accordingly).

## Setting Type Manually

Users with the admin role can manually set the type of an album. 

To do so, open the album's context menu and tap 'Change Album Type'.
