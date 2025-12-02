It is possible to categorise and filter songs based on their *type*. 

## Available Types

Meelo supports the following song types:

- Original
- Live
- Acoustic
- Remix
- Instrumental
- A Cappella
- Edit
  - Of the original version.
  - If the song is an edit of a remix, it will be categorized as 'Remix'
- Clean
- Demo
- Medley
- Non-Music (e.g. Interviews)

## Automated Type Recognition

Meelo can automatically detect the type of songs based on their name.

The detection algorithm is quite naive and leverages commonly-used keyword. For example:

- 'My Song (Remix)' would be typed as Remix
- 'My Song (Live)' would be recognized as a Live rendition
- 'My Song (Rough Mix)' would be defined as Demo
- 'My Song (Instrumental Mix)' would be an Instrumental
- 'My Song (Instrumental Break Down Mix)' would be a Remix

You can find the detection algorithm [here](https://github.com/Arthi-chaud/Meelo/blob/9ea445d4caff11fbe07ef7e0930e5a1fca84f121/server/src/parser/parser.service.ts#L313)

## Setting Type Manually

Users with the admin role can manually set the type of a song. 

To do so, open the song's context menu and tap 'Change Song Type'.