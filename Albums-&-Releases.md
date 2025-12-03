Meelo supports album variants, dubbed _releases_. 
You can see a release as a version of an album. Each album has a main _master_ release. 

When you are browsing a list of albums, you are actually browsing a list of master releases. Therefore, in such album lists, only one release per album will be listed.

## Grouping releases into albums

Meelo can identify that a release belongs to an album based on its name. For example, the following releases would belong to one single album named `Music`:

- `Music (Bonus Track Edition)`
- `Music (International Version)`
- `Music (Tour Edition)`
- `Music (US Pressing)`
- `Music (Remastered)`

The parser looks for [specific keywords](https://github.com/Arthi-chaud/Meelo/blob/fd31839d04b0c1210c78934fef49fa1e4a6b53d6/server/src/parser/parser.service.ts#L616) in brackets/parentheses to extract and isolate the original album name.

### Shortcomings

This approach has some shortcomings: two releases of the same album (in theory) without a _base_ name in common cannot be linked together. The same apply if the keywords are not in parentheses. 

Therefore, Meelo will not group `Brat` and `Brat and It's the Same but There's Three More Songs So It's Not` under a common album named `Brat`. A workaround would be to name the second album `Brat (and It's the Same but There's Three More Songs So It's Not Edition)` 

## Setting the master release

By default, the maser release of an album is the first release to be scanned.

However, on the web and mobile apps, admin users can set master releases by opening a release's context menu and tap 'Set as master'

## Listing an album's releases

On the web and mobile apps, an album's releases are listed on said album's page
<img width="500" src="https://github.com/user-attachments/assets/bd86a9a7-c713-4e42-8a43-af725cea3369" />

