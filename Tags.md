# Tags Documentation
Similar to [OpenStreetMap](https://wiki.openstreetmap.org/wiki/Map_features).

The same tag might have a different meaning for different types of files. E.g. size or style can imply different meanings for a map or an engine.

## Security considerations
Clients must make sure they handle the data safely. For example web clients must protect against XSS or SQL injection on their own, applications must handle filenames safely (e.g. don't allow maliciously crafted paths to overwrite files, don't crash if the local filesystem does not support a filename, etc.).

We plan to have some automated attempts at sanitation but **the data must not be trusted**.

# `release_date`
- The date at which the file was publicly released.
- The exact release date might not be known, so it is allowed to specify just a year or year & month.
- The exact release date might be hard to determine. We don't care about time zones. Try to use an official date, e.g. from a readme or a website where the - release happened.
- The release date might be unknown for a package.
- Optional, may not exist
- Maybe only appear once, not multiple times
- Allowed values
  - `YYYY`
  - `YYYY-MM`
  - `YYYY-MM-DD`
- Examples
  - `1998`
  - `2000-04`
  - `2021-12-31`

# `author`
- A author of the file, e.g. a mapper, a programmer or an artist.
- Best use the name of the artist as they used at the time of the release.
- Do not use a person's real name unless they used it in a readme file of the package, use it as their handle or explicitly expressed a wish for it to be used.
- It can make sense to check if the author's name already exists for other packages and use the exact same spelling.
- An author might be unknown for a package.
- Optional, may not exist
- May appear multiple times, so that a package can have multiple authors
- Allowed values
  - Any printable characters?
- Examples
  - `czg`
  - `Foo "baz" BaR`
  - ``<[666]/`\*@‽>``
  - `😇^`

# `author:ROLE`
TODO
e.g. `author:music=foo`, `author:models=bar`, `author:story=baz`

# `title`
TODO
- May only appear once, not multiple times
- Allowed values
  - Any printable characters?
- Examples
  - `foo`
  - `Foo "baz" BaR`
  - ``<[666]/`\*@‽>``
  - `😇^`

# `title:alternative`
TODO
- May appear multiple times, so that a package can have multiple alternative titles
- Allowed values
  - Any printable characters?
- Examples
  - `foo - the fooing`
  - `Foo legacy`

# `filename`
- A filename is or was publicly used for the file.
- Sometimes people release files with multiple filenames, e.g. foo\_v123.zip and  foo.zip for convenience and easy linking. We want to archive all those names.
- Sometimes third parties rename files. We also want to archive those names.
- Do not invent new filenames.
- Use the exact spelling and capitalization that you encountered the file with.
- May appear multiple times, so that a package can have multiple filenames
- Allowed values
  - Any filename that would be valid on expectable filesystems like
    - DOS? FAT16/FAT32, NTFS etc
    - ext2/3/4 etc
    - MacOS whatever
    - etc
    - Amiga, Saturn, N64, PlayStation, ... does this make sense?
- Examples
  - `foo.zip`
  - `Ba4.eXe`
  - `\%€:@\*`
  - `CON`
  - `..`
  - ` Space in front and end`
  - `.dots.`

**Warning: Make sure to sanitize the filename(s) before using it in for display or writing files. This applies to any data, but do take special care for anything that touches your users' file systems.**

# `version`
TODO
Can be anything, full author control... hopefully sortable

# `game`
- A game that this file is designed for or related to.
- In general Quaddicted is primarily focused on Quake (1), but many files might be for other games too, e.g. texture packs, media or editors. Also how about supporting more Quakes :O
- Optional, may not exist
- May appear multiple times, so that a package can be used for, or be related to, multiple games
- Allowed values
  - Any lowercase ASCII characters?
- Examples
  - `quake`
  - `quake2`
  - `doom`
  - `half-life`
  - `<[666]/\*@>  ?`

# More random tag examples
- `commercial=true`
- `format=opus`, `format=bsp29`, `format=map`, `format=valve220`, `format=qkm`
- `monsters:nightmare:124`


