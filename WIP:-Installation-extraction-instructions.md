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

For example for https://github.com/Quaddicted/quaddicted-data/blob/main/json/by-sha256/87/8769d2a9785f2ec4e9232ce0b3bd595b1243cdb5a6bf47e697eb71698252ff6a.json

```
# just the keys (=paths) from the files mapping:
files = [
    "24h_jam/",
    "24h_jam/24h_mukor-compile.map",
    "24h_jam/24h_mukor.lit",
    "24h_jam/24h_mukor.txt",
    "24h_jam/24h_naitelveni.bsp",
    "24h_jam/24h_naitelveni.lit",
    "24h_jam/24h_naitelveni.map",
    "24h_jam/24h_newhouse.bsp",
    "24h_jam/24h_newhouse.lit",
    "24h_jam/24h_newhouse.map",
    "24h_jam/24hjam.png",
    "24h_jam/24hrs_mukor.bsp",
    "24h_jam/env/moonhigh_bk.tga",
    "24h_jam/env/moonhigh_dn.tga",
    "24h_jam/env/moonhigh_ft.tga",
    "24h_jam/env/moonhigh_lf.tga",
    "24h_jam/env/moonhigh_rt.tga",
    "24h_jam/env/moonhigh_up.tga",
]
```

```
"extractmapping": {
 "/": "/24h_jam/maps/",
 "/24h_jam/24hjam.png": "/24h_jam/24hjam.png",
 "/24h_jam/env/": "/24h_jam/gfx/env/"
}
```

Above example would be extracted like this:

```
/24h_jam/24h_mukor-compile.map -> /24h_jam/maps/24h_mukor-compile.map
/24h_jam/24h_mukor.lit -> /24h_jam/maps/24h_mukor.lit
/24h_jam/24h_mukor.txt -> /24h_jam/maps/24h_mukor.txt
/24h_jam/24h_naitelveni.bsp -> /24h_jam/maps/24h_naitelveni.bsp
/24h_jam/24h_naitelveni.lit -> /24h_jam/maps/24h_naitelveni.lit
/24h_jam/24h_naitelveni.map -> /24h_jam/maps/24h_naitelveni.map
/24h_jam/24h_newhouse.bsp -> /24h_jam/maps/24h_newhouse.bsp
/24h_jam/24h_newhouse.lit -> /24h_jam/maps/24h_newhouse.lit
/24h_jam/24h_newhouse.map -> /24h_jam/maps/24h_newhouse.map
/24h_jam/24hjam.png -> /24h_jam/24jam.png
/24h_jam/24hrs_mukor.bsp -> /24h_jam/maps/24hrs_mukor.bsp
/24h_jam/env/moonhigh_bk.tga -> /24h_jam/gfx/env/moonhigh_bk.tga
/24h_jam/env/moonhigh_dn.tga -> /24h_jam/gfx/env/moonhigh_dn.tga
/24h_jam/env/moonhigh_ft.tga -> /24h_jam/gfx/env/moonhigh_ft.tga
/24h_jam/env/moonhigh_lf.tga -> /24h_jam/gfx/env/moonhigh_lf.tga
/24h_jam/env/moonhigh_rt.tga -> /24h_jam/gfx/env/moonhigh_rt.tga
/24h_jam/env/moonhigh_up.tga -> /24h_jam/gfx/env/moonhigh_up.tga
```

### Example code
```python
from contextlib import suppress
from pathlib import Path


def find_target_path(file: Path, rules: dict[Path, Path | None]) -> Path | None:
    """Returns the designated target path for the specified file.

    All paths must use leading slashes.

    Note: pathlib.Path does not differentiate between files and directories. Make sure
          you filter out directories from the "files" mapping before using this function.

    Args:
        file: Absolute path to a file
        rules: Mapping of source files to target paths
    """
    # most specific matching rule wins (=longest matching path)
    with suppress(KeyError):
        return rules[file]  # file-specific rule if exist

    matching_rules = [
        rule_from for rule_from in rules.keys() if rule_from in file.parents
    ]
    print(matching_rules)
    if not matching_rules:
        return None

    sorted_rules = sorted(matching_rules, key=lambda r: len(r.parents), reverse=True)
    most_specific_rule = sorted_rules[0]

    return rules[most_specific_rule] / file.name


def find_target_paths(
    files: list[str], extractmapping: dict[str, str | None]
) -> dict[Path, Path]:

    # Files in the metadata are without leading slashes, so we add them here for compatibility with the rules
    # Also we do not want to create (empty) directories, only those required by the rules
    files = [Path("/" + file) for file in files if not file.endswith("/")]

    # Collect the rules, making sure that ignore rules (target is None) are handled correctly
    rules = {
        Path(rule_from): Path(rule_to) if rule_to else None
        for (rule_from, rule_to) in extractmapping.items()
    }

    file_target_paths = {}
    for file in files:
        target_path = find_target_path(file, rules)
        if target_path:
            file_target_paths[file] = target_path
        else:
            print(
                f"No target path specified for {file}. Maybe on purpose, maybe an oversight?"
            )

    return file_target_paths


if __name__ == "__main__":
    file_target_paths = find_target_paths(files, extractmapping)
    for file, target_path in file_target_paths.items():
        print(f"{file} -> {target_path}")
```