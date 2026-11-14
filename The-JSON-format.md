This page describes the JSON format that Quaddicted uses to be able to describe all the various kinds of files released for and about Quake.

- We use an indentation of 1 space
- JSON documents in this repository should end with a single newline
- The names/keys are ordered alphabetically (in this repo, not necessarily when returned by an API)

# The bare minimum
- `bytes`: The size of the file in bytes, as integer
- `sha256`: The [SHA256](https://en.wikipedia.org/wiki/SHA-2) "checksum" of the file, as a hexadecimal string

```
{
 "bytes": 12345,
 "sha256": "8bffc560aa13962c7b0a228efaa6e4e877e4af64e34fb8fc995a7b2b69f0e47d"
}
```

# Optional, common top-level keys
- `description`: A short and objective description of the file.
- `files`: Details on files within the file, if applicable. Each file's key is its path inside the main file, e.g. `dirA/dirB/foo.ext`. Keys: `bytes`, `sha256`, `timestamp` if available, `files` if more files inside this file exist (e.g. for files within a ZIP file within a PAK file). Directories can be denoted with a trailing forward slash `/`.
- `install`: Instructions for automated installation TODO document, see https://github.com/Quaddicted/quaddicted-data/wiki/WIP:-Installation-extraction-instructions
- `json_version`: A version tag to indicate changes in the "standard" structure of the JSON document, not well maintained so far.
- `tags`: A list of key=value pairs used for any other information about the file, e.g. a title, authors, a release date, etc. See [Tags](tags) for more information.
- `urls`: A list of download locations of the file as URLs, not necessarily hosted on quaddicted.com

## Example
```
{
 "bytes": 371605,
 "description": "This level is a near 100% conversion with full Doom2 textures.",
 "files": {
  "doom2_01.bsp": {
   "bytes": 1087656,
   "sha256": "032a18e014f4e249407f76908afd664ae85f273c3e1a6fdbd358112814893e9e",
   "timestamp": "1997-11-16T14:06:50.000Z"
  },
  "doom2_01.txt": {
   "bytes": 4605,
   "sha256": "ffe0b44dd487d4969eb4e79a5b4c76e8b0ab2c5707e34b905dd73b15c503c307",
   "timestamp": "1997-11-16T15:05:28.000Z"
  }
 },
 "install": {
  "extract": "/id1/maps/"
 },
 "json_version": "2025.09.27",
 "sha256": "4319614d3b169b1e85caa25eed557d2f3f8f6294710dd02a6bf964917935754e",
 "tags": [
  "author=Peter Lomax",
  "filename=doom2_01.zip",
  "game=quake",
  "game_mode=singleplayer",
  "map_size=small",
  "nonspecific_tag=textures",
  "release_date=1997-11-16",
  "theme=base",
  "theme=doom",
  "title=Doom2 Map01 - Entryway",
  "type=map"
 ],
 "urls": [
  "https://www.quaddicted.com/filebase/doom2_01.zip",
  "https://www.quaddicted.com/files/by-sha256/43/4319614d3b169b1e85caa25eed557d2f3f8f6294710dd02a6bf964917935754e/doom2_01.zip"
 ]
}
```

You might see files with more than these top-level keys, but please consider those optional and ephemeral.