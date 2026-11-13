The JSON format has a top-level key named `install` which contains a mapping of installation instructions. This can be used to provide machine-readable instructions for installing/extracting a package. Many files are not a straight "unzip to specific directory" installation but require the user to put files into different locations.

In theory the `install` mapping can hold different and complex instructions, maybe even requiring the execution of preparation steps or to install only parts of a package (imagine a mod that comes with a bundled engine that could be used separatedly as well). At the moment there is only a `extractmapping` instruction set, which allows to specify simple "things from _this_ path go into _that_ path" rules.

# TODO
- [ ] Currently many packages use `{base}` to denote the Quake directory. This will be dropped. 
- [ ] Currently many packages use `extract` for simple "extract everything into THIS directory" logic. This will be converted into simple `extractmapping` instructions.
- [ ] Currently many packages have a `zipbasedir` tag (which mirrors `extract` rules). This will be dropped.

# `extractmapping`

`extractmapping` is a mapping that allows moving files and directories to specific paths, potentially renaming them in the same step.

Each key-value pair in the mapping is a _source_/_from_ -> _target_/_to_ relationship. The key specifies which path is affected, the value specifies where it should be written to.

The most specific rule wins: For each file in the archive, find the longest key that matches its path and apply it. If no key matches, the file can be skipped and ignored.

All keys and values should start with a slash `/`:
- The leading slash `/` in the _key_ means the root of the (source) archive.
- The leading slash `/` in the _value_ references the Quake directory (e.g. where `quake.exe` and the `id1` directory are). Of course clients may interpret this however they like.

For example:

`"extractmapping": {`
 `"/": "/24h_jam/maps/",`
 `"/24h_jam/24hjam.png": "/24h_jam/24jam.png",`
 `"/24h_jam/env/": "/24h_jam/gfx/env/"`
`}`

Above example would be extracted like this:

`/24h_jam/24h_mukor-compile.map -> /24h_jam/maps/24h_mukor-compile.map`
`/24h_jam/24h_mukor.lit -> /24h_jam/maps/24h_mukor.lit`
`/24h_jam/24h_mukor.txt -> /24h_jam/maps/24h_mukor.txt`
`/24h_jam/24h_naitelveni.bsp -> /24h_jam/maps/24h_naitelveni.bsp`
`/24h_jam/24h_naitelveni.lit -> /24h_jam/maps/24h_naitelveni.lit`
`/24h_jam/24h_naitelveni.map -> /24h_jam/maps/24h_naitelveni.map`
`/24h_jam/24h_newhouse.bsp -> /24h_jam/maps/24h_newhouse.bsp`
`/24h_jam/24h_newhouse.lit -> /24h_jam/maps/24h_newhouse.lit`
`/24h_jam/24h_newhouse.map -> /24h_jam/maps/24h_newhouse.map`
`/24h_jam/24hjam.png -> /24h_jam/24jam.png`
`/24h_jam/24hrs_mukor.bsp -> /24h_jam/maps/24hrs_mukor.bsp`
`/24h_jam/env/moonhigh_bk.tga -> /24h_jam/gfx/env/moonhigh_bk.tga`
`/24h_jam/env/moonhigh_dn.tga -> /24h_jam/gfx/env/moonhigh_dn.tga`
`/24h_jam/env/moonhigh_ft.tga -> /24h_jam/gfx/env/moonhigh_ft.tga`
`/24h_jam/env/moonhigh_lf.tga -> /24h_jam/gfx/env/moonhigh_lf.tga`
`/24h_jam/env/moonhigh_rt.tga -> /24h_jam/gfx/env/moonhigh_rt.tga`
`/24h_jam/env/moonhigh_up.tga -> /24h_jam/gfx/env/moonhigh_up.tga`

### Example code

`file` is a `pathlib.Path` object from the `files` mapping. `rules` is the `extractmapping` entries parsed as `pathlib.Path` objects.

```
def find_target_path(file: Path, rules: dict[Path, Path|None]) -> Optional[Path]:
    # most specific matching rule wins (=longest matching path)
    with suppress(KeyError):
        return rules[file]  # file-specific rule if exist

    matching_rules = [rule_from for rule_from in rules.keys() if rule_from in file.parents]
    if not matching_rules:
        return None

    sorted_rules = sorted(matching_rules, key=lambda r: len(r.parents), reverse=True)
    most_specific_rule = sorted_rules[0]

    return rules[most_specific_rule] / file.name
```