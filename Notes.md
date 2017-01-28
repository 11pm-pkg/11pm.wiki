### Future dependencies

Not all of these will definitely be used. URLs are to homepages and sizes are the size of the `.so` on my Ubuntu machine, according to `ls -hl`.

- Memory management?
  - ~~talloc (https://talloc.samba.org) - 79K~~
- Argument parsing
  - argtable3 (http://www.argtable.org) - ??K
    - Not in any package managers currently, but single-file source (vendorable)
  - argtable2 (http://argtable.sourceforge.net) - 26K
- JSON parsing
  - ~~json-c? (https://github.com/json-c/json-c/wiki) - 43K~~
    - **NOTE**: may increase memory management complexity.
  - Own parser
    - Do in a manner that fits in a for loop
- File downloading
  - libcurl (https://curl.haxx.se/) - 447K
- Archive handling
  - libarchive (http://www.libarchive.org/) - 700K
- Database
  - SQLite (https://sqlite.org/) - 1.1M
- Git handling
  - libgit2 (https://libgit2.github.com/) - 879K