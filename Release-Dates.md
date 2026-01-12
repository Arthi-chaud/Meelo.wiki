Both Album and Release entities can have a release date. These dates can be sources from local metadata and external providers.

## Local Metadata

Using regular expressions in the settings (see [here](https://github.com/Arthi-chaud/Meelo/wiki/Setup:-Settings)), it is possible for Meelo to pick up the release _year_ (and not full date) using the `OriginalYear` and `Year` group.

Meelo can also detect these release dates using embedded metadata, using the `originaldate`, `originalyear` tags (for albums) and `date`, `year` tags (for releases). If the album's release date is absent from local metadata, the release's release date will be used.

## Overwrite policy

When retrieving metadata from external providers, Meelo can find a date that does not match the one found in local metadata. In such case, this date will be overwritten with the one from external providers if the 'local' date is incomplete (i.e. only has a year, not a month or a day). E.g. `2005-01-01` would be overwritten. 

The same policy applies when multiple releases of a same album provide have a differing embedded `originaldate`  tag.