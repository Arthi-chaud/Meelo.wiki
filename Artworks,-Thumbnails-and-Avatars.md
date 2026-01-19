Albums, releases, songs, tracks, and videos can have an illustration (usually an artwork, or a thumbnail in the case of videos). Just like iTunes, illustrations can even be disc- and track-specific.

Illustrations are attached to the lowest-level entity in the hierarchy. For example:

- An album's artwork is the artwork of its master release
- A song's artwork is the artwork of its master track
- A video's thumbnail is the thumbnail of its main track
- A track's artwork is either (ordered by priority):
  - specific to that track, or
  - from the disc it belongs to, or
  - from the release it belongs to
- A release's artwork is either (ordered by priority):
  - A non-disc specific artwork
  - The first disc's artwork
  - The first track's artwork

In the case of Video albums, this means that it is possible to have one illustration as the release's artwork and have a thumbnail for each video track.

## Sourcing

Artist avatars are automatically downloaded from external metadata providers.

Albums/release artworks have to be sourced by the user but can be automatically extracted if:
- it is embedded in the media file
- a file named `cover.jpg` or `cover.jpeg` is in the same folder as the media file.

The settings in `settings.json` must be tweaked to fit what work for you. 
The `source` settings defines where to look for metadata and illustrations. If set to `embedded`, it will use embedded illustrations; if it's set to `path`, it will look for `cover.jpg` files.
For more flexibility, you can set `order` to `preferred` to `preferred` if you want to use embedded metadata but still look for `cover.jpg`s.

By default, video thumbnails are extracted automatically by looking for the first key-frame with a face in it. 
Additionally, if the [`useEmbeddedThumbnails` setting](https://github.com/Arthi-chaud/Meelo/wiki/Setup:-Settings#content-of-settingsjson) is set to `true`, the embedded illustration will be used as a thumbnail instead.

## Manually Setting Illustrations

On the web app, admin users can manually upload custom avatars/illustrations using URLs by opening the entity's context menu and tap 'Update Illustration'.

