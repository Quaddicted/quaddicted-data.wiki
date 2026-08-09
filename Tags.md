# Tags
Similar to [OpenStreetMap](https://wiki.openstreetmap.org/wiki/Map_features).

A _tag_ is a string containing at least 3 characters, one of them must be a `=` character surrounded by characters.  
The leftmost `=` character separates _key_ and _value_.  
There may exist `=` characters in the _value_.  
The _key_ may contain the characters `a-z0-9_:`.  
The _key_ must contain at least one `a-z` character.  
The _key_ must not start or end with a `:` character.  
The _key_ must not start with a number.  

Tags are unordered. The Quaddicted API probably returns them in alphabetical order but don't rely on that.

## Qualifiers
If the _key_ contains one or more `:` characters, the strings between or after the `:` describe a qualification or hierarchy in specialisation from left to right. The leftmost part is the main _key_. E.g. `author:music=foo`, `sources:maps:license=WTFPL`, `general_group:some_qualifier:extra_qualifier`. OpenStreetMap calls this concept [namespacing](https://wiki.openstreetmap.org/wiki/Namespace).

- For some _keys_ it can be fine to aggregate all _values_ regardless of their _key_ suffixes, e.g. showing all kinds of `author:*`s as a package as some kind of generic "authors". For other _keys_ this can be dangerous, e.g. you should not aggregate different licenses of a package as that might give the impression that the whole package is licensed in a certain way, even if that is not actually the case.
- If your tool cannot handle certain kinds of qualifiers, best just display the whole `tag` verbatim without any fancy formatting
- The same _tags_ might have different meanings for different types of files. E.g. `size` or `style` can mean different things for a map versus an engine. 

## Parsing tags programmatically
- Separate the _tag_ string into _key_ and _value_ by splitting it at the leftmost `=` character
- Separate the _key_ into its "specialisations" by splitting it at every `:` character

# Security considerations
Clients must make sure they handle the data safely. For example web clients must protect against XSS or SQL injection on their own, applications must handle filenames safely (e.g. don't allow maliciously crafted paths to overwrite files, don't crash if the local filesystem does not support a filename, etc.).

We plan to have some automated attempts at sanitization but **the data must not be trusted**.

# Main tags
These tags should exist for pretty much every package.

## `author`
- A author of the file, e.g. a mapper, a programmer or an artist.
- Best use the name of the artist as they used at the time of the release.
- Do not use a person's real name unless they used it in a readme file of the package, use it as their handle or explicitly expressed a wish for it to be used.
- It can make sense to check if the author's name already exists for other packages and use the exact same spelling.
- An author might be unknown for a package.
- Cardinality:
  - Optional, may not exist
  - May appear multiple times, so that a package can have multiple authors
- Allowed values:
  - Any printable characters plus space (space must not be leading or trailing)
- Examples:
  - `czg`
  - `Foo "baz" BaR`
  - ``<[666]/`\*@‽>``
  - `😇^`
  - `"a`
  - `b'`
  - `a"'b`

## `filename`
- A filename is or was publicly used for the file.
- Sometimes people release files with multiple filenames, e.g. foo\_v123.zip and  foo.zip for convenience and easy linking. We want to archive all those names.
- Sometimes third parties rename files. We also want to archive those names.
- Do not invent new filenames.
- Use the exact spelling and capitalization that you encountered the file with.
- A file might be the result of ripping media that has no explicit filenames, so there might be no known filename
- Cardinality:
  - Optional, may not exist
  - May appear multiple times, so that a package can have multiple filenames
- Allowed values:
  - Any filename that would be valid on expectable filesystems like
    - DOS? FAT16/FAT32, NTFS etc
    - ext2/3/4 etc
    - MacOS whatever
    - etc
    - Amiga, Saturn, N64, PlayStation, ... does this make sense?
- Examples:
  - `foo.zip`
  - `Ba4.eXe`
  - `\%€:@\*`
  - `CON`
  - ` Space in front and end`
  - `.dots.`

**Warning: Make sure to sanitize the filename(s) before using it in for display or writing files. This applies to any data, but do take special care for anything that touches your users' file systems.**

## `game`
- A game that this file is designed for or related to.
- In general Quaddicted is primarily focused on Quake (1), but many files might be for other games too, e.g. texture packs, media or editors. Also how about supporting more Quakes :O
- Cardinality:
  - Optional, may not exist
  - May appear multiple times, so that a package can be used for, or be related to, multiple games
- Allowed values:
  - Any printable lowercase ASCII characters
- Examples:
  - `quake`
  - `quake2`
  - `doom`
  - `half-life`
  - ``<[666]/`\*@‽>``

## `game_mode`
- TODO is there an existing ontology for this?
- Cardinality:
  - Optional, may not exist
  - May appear multiple times, so that a package can be used for, or be related to, multiple game modes
- Allowed values
  - Any printable lowercase ASCII characters
- Examples
  - `singleplayer`
  - `coop`
  - `deathmatch`
  - `ctf`
  - ``<[666]/`\*@‽>``

## `release_date`
- The date at which the file was publicly released.
- The exact release date might not be known, so it is allowed to specify just a year or year & month.
- The exact release date might be hard to determine. We don't care about time zones. Try to use an official date, e.g. from a readme or a website where the - release happened.
- The release date might be unknown for a package.
- Cardinality:
  - Optional, may not exist
  - Maybe only appear once, not multiple times
- Allowed values:
  - `YYYY`
  - `YYYY-MM`
  - `YYYY-MM-DD`
- Examples:
  - `1998`
  - `2000-04`
  - `2021-12-31`

## `title`
- The most appropriate title of the package.
- If the author(s) specified a title, e.g. in a readme file, this title should be used.
- Alternative titles can be stored in the `alternative_title` tag.
- This tag should be used as main title for the package by frontends.
- Cardinality:
  - May only appear once, not multiple times
- Allowed values:
  - Any printable characters plus space (space must not be leading or trailing)
- Examples:
  - `foo`
  - `Foo "baz" BaR`
  - ``<[666]/`\*@‽>``
  - `😇^`
  - `"a`
  - `b'`
  - `a"'b`

## type
Todo, kind of messy already but might be ok to build upon
- Cardinality:
  - Optional, may not exist
  - May appear multiple times, so that a package might be of multiple types
- Allowed values:
  - Any printable lowercase ASCII characters
- Examples:
  - `map`
  - `episode`
  - `mappack`
  - `mapjam`
  - `speedmapping`
  - `engine`
  - `video`
  - ``<[666]/`\*@>``

# Package Management
Tags related to package management and dependencies.

## `depends`
- TODO
- Simple
- with version
- with ><=version
- Cardinality:
  - Optional, may not exist
  - May appear multiple times, so that a package might depend on multiple other packages


## `provides`
- TODO 
- Simple
- with versionnumber
- Cardinality:
  - Optional, may not exist
  - May appear multiple times, so that a package might provide multiple things

## `release_group`
- TODO Bad Name...
- Cardinality:
  - Optional, may not exist
  - May appear multiple times, so that a package might be part of multiple release groups

## `version`
- TODO 
- Can be anything, full author control... hopefully sortable
- Cardinality:
  - Optional, may not exist
  - Maybe only appear once, not multiple times

# Below is thoughts, ideas, potential examples with no actual usage yet
- `commercial=true`
- `format=opus`, `format=bsp29`, `format=map`, `format=valve220`, `format=qkm`
- `monsters:nightmare:124`

## Qualifiers
### `author:ROLE`
- TODO
- e.g. `author:music=foo`, `author:models=bar`, `author:story=baz`

### link
- TODO
- `link:homepage`
- `link:review`
- `link:playthrough`

## `alternative_title`
- Can be used to store alternative titles for a package, e.g. if a package is known under a nickname or had a well-known working title that people continue(d) to use after the release.
- May appear multiple times, so that a package can have multiple alternative titles
- Allowed values
  - Same as for `title`
- Examples
  - `foo - the fooing`
  - `Foo legacy`