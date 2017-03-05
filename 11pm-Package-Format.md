11pm is a _source-based_ package manager - that is, when a user wishes to install a package, 11pm downloads the source and compiles it. In order to do this, it needs to know where to get that source and how to compile it - this is what the _package description_ does.

The purpose of the package description is to provide a reusable set of instructions. The same description could be used by 11pm users on entirely distinct distributions, and even by other package managers.

Note that package descriptions can't, by themselves, be synchronised with a server. See the _[repository docs]_ for how to do this.

A _package_ is a directory containing a number of JSON files with specific names. Files not recognised as a part of a package are completely ignored by 11pm (unless mentioned in one of the JSON files). They are described [below](#recognised-files).


Convenience tools
-----------------

There is also a tool to generate the JSON files from a single YAML file, using an intuitive and more pleasant format with some super-useful extra features. It is the recommended way to write package descriptions. The JSON format described here is the one used directly by 11pm, since it is simpler to implement (and probably less error-prone) as a whole.


Description policy
------------------

11pm is designed around ideas similar to libraries - stop rewriting the build instructions for each package in each distribution, instead write one set of instructions that everyone can use. For this reason, a package description should never pass arguments to the build system (except those required to comply with the fake-install strategy used by 11pm) or apply patches.

If there is a particularly useful patch that you think important to include (e.g. to remove bash-isms from configure scripts), you may include the patch in the package directory. You must still refrain from trying to apply the patch in your package description - leave that decision to the build configurations.

11pm packages allow multiple versions to be specified for a package. There is no way to specify which version of a packages is "stable" or "recommended" - that is one of the roles of the _[build configuration]_. A proper 11pm package will always specify all versions released (although some delay is expected between an upstream version being released and the package being updated).


Recognised files
----------------

There are two types of files - one `package.json` file and many `version-*.json` files. `package.json` gives general information relating to the package, while `version-*.json` indicates how to build a particular version. Details are given below.


### `package.json` ###

This file provides information about the package as a whole. It consists of a JSON object, with the following structure. All properties are required.

- `"id"` (string): The unique ID for this package. See the [ID format](11pm-ID-Format).
- `"name"` (string): This is a shorter, more user-friendly name for the package.
- `"info"` (object): Various package metadata.
  - `"homepage"` (string): The canonical HTTP homepage for the package.
  - `"summary"` (string): A short, one-sentence description of the package. It could easily be the first sentence of the description. It should fit within 70 characters for comfortable display on an 80-wide terminal.
  - `"description"` (string): A long description of the package, usually one or two paragraphs. It could be the first one or two paragraphs of the README, however the only requirement is that it accurately represents the package.
- `"versions"` (array of strings): List of available versions. Each entry corresponds to one `version-*.json` file. It must be sorted in numerically ascending order - for example Node.js 4.7.0 comes before 6.0.0 (even though the former is more recent). Example: `[ "1.0.0", "1.0.1", "1.1.0", "2.0.0" ]` (note: do not include a leading 'v' as you might for a VCS tag).


### `version-*.json` ###

Each of these files provides the information required by 11pm to build the package. The `*` must be replaced with the exact string as found in the `"versions"` array in `package.json`, e.g. `version-1.7.3.json`. It consists of a JSON object, with the following structure. All properties are required, unless otherwise marked.

- `"source"` (object): Information for downloading the source archive. Only tarballs are supported, and only `.gz`, `.bz2`/`.bzip2`, and `.xz` compression methods should be used (no compression is also fine).
  - `"urls"` (array of strings): Fully-qualified URLs to download the archive from. They will be tried in order. HTTP, HTTPS, and FTP are supported. See the [mirrors note](#mirrors) below for more details.
  - `"mirror-friendly"` (boolean, optional): Defaults to `true`. Other valid values are `false` and `"ABSOLUTELY_NOT"`. See the [note on mirrors](#mirrors) below.
  - `"MD5"` (string, optional): Hexadecimal hash of the tarball (exactly as downloaded), calculated using the MD5 algorithm. At least one hash must be provided.
  - `"SHA1"` (string, optional): Hexadecimal hash of the tarball (exactly as downloaded), calculated using the SHA-1 algorithm. At least one hash must be provided.
  - `"SHA256"` (string, optional): Hexadecimal hash of the tarball (exactly as downloaded), calculated using the SHA-256 algorithm. At least one hash must be provided.
  - `"SHA512"` (string, optional): Hexadecimal hash of the tarball (exactly as downloaded), calculated using the SHA-512 algorithm. At least one hash must be provided.
- `"extract-directory"` (string, optional): Extract the archive in the given subdirectory, instead of the default. Does not change where scripts are run from. This directory may or may not exist, it and any parent directories will be created if need be. The path must be normalised, and not go into any parent directories.
- `"change-directory"` (string, optional): Switches to the specified directory before running commands. This directory may or may not exist, it and any parent directories will be created if need be. The path must be normalised, and not go into any parent directories. This will usually be used, since most archives put everything in a subdirectory and 11pm doesn't try to detect this. It might also be useful if the package should be built from a subdirectory (e.g. gcc, CMake packages, etc.).
- `"instructions"` (object): Commands for running various build-related tasks. See the [commands note](#commands) for info on how commands are executed.
  - `"build"` (string): Instructions for building/compiling the package. This includes any configure steps (e.g. `./configure`, running cmake, etc.).
  - `"install"` (string): Instructions for installing the package's files. All files **must** be installed into `DESTDIR`, so that 11pm can track them.
  - `"test"` (string, optional): Instructions to run tests for the package. If this command is run, it will be after running `build` but before running `install`. If this command exits with code `0`, then the tests are considered to have passed. Otherwise, the user will be given the chance to examine the output and decide whether or not to continue.


Notes
-----

### Mirrors ###

Users can register mirrors with 11pm. When a mirror is registered, downloads will be attempted from that mirror. If one mirror fails to download, the next will be tried. If all mirrors fail (e.g. the file is not available on that mirror), then 11pm will try to download from the original URLs.

If the `"mirror-friendly"` property is `false`, then instead the original URLs will be tried first. A mirror will still be used if the file cannot be obtained from the original URLs.

If the `"mirror-friendly"` property is `"ABSOLUTELY_NOT"`, then 11pm will only download from the original URLs, never an 11pm mirror. This may be desirable if, for example, the package contains important public keys (e.g. root certificates), that absolutely must not be altered or added to.

To get the URL for downloading from a mirror, the protocol is stripped from the origin and the resulting string is joined with the mirror string. For example, if a tarball is located at `https://github.com/11pm-pkg/11pm/releases/v1.0.0/11pm-1.0.0.tar.gz`, and the mirror is `https://mirror.example.com/11pm`, then the resulting URL will be `https://mirror.example.com/11pm/github.com/11pm-pkg/11pm/releases/v1.0.0/11pm-1.0.0.tar.gz`.


### Commands ###

There are two formats for command strings. The default working directory is that where the archive was extracted, though this can be changed using the `"change-directory"` property. To facilitate 11pm's fake-install strategy, as well as installing to arbitrary prefixes, various other environment variables are available at to all commands. They are listed below.

If the command starts with `#@`, then the rest is the path to an executable file, relative to the package directory. An example is `"#@scripts/build.py"`, which will execute the file `build.py` in the `scripts` subdirectory of this package description (assuming it is marked executable and has the right shebang line).

Otherwise, the command is interpreted as a shell command, and run via `sh -c`. For example, if the command in the script is `./configure "$@" && make`, then the actual command run will be equivalent to `sh -c './configure "$@" && make' -- arg1 arg2 arg3`.

Build configurations are expressed in terms of _environment variables_ and _build arguments_. The arguments are passed as program arguments to the command, so for the above example these arguments are `arg1`, `arg2`, and `arg3`. For executable files (i.e. commands starting with `#@`), these are provided simply as arguments to that executable file. Environment variables are self-explanatory, though you'd only rarely write commands to make use of custom variables yourself (usually the build system would take care of it).

Extra environment variables:

- `PKGDEFDIR` is the package definition directory.
- `PKGVERSTR` is the version string for this package, e.g. `1.0.0`.
- `PREFIX` is the final install prefix, e.g. `/usr`. Note that the install step must instruct the build system to put the files into `DESTDIR`.
- `SYSCONFDIR` is the preferred configuration directory root, e.g. `/etc`. Note that many packages' build systems will add its own directory to this, so you'll want to be sure if you're specifying another name.
- `DESTDIR` is the directory in which the install must be faked, e.g. `/usr/11pm/install/github.com/11pm-pkg/11pm/1.0.0/`. It will always have a trailing slash.
- `FPREFIX` is equivalent to `${DESTDIR}${PREFIX}`. You may find this useful if the package's build system can't use `DESTDIR` cleverly.
- `FSYSCONFDIR` is equivalent to `${DESTDIR}${SYSCONFDIR}`. You may find this useful if the package's build system can't use `DESTDIR` cleverly.

For the sake of reference, the basic form used by 11pm (which is like any autotools package) is like so. If you're writing the JSON, make sure you properly escape the double-quotes.

- `change-directory`: `11pm-1.0.0`
- `instructions`:
  - `build`: `./configure --prefix="$PREFIX" --sysconfdir="$SYSCONFDIR" "$@" && make`
  - `install`: `make DESTDIR="$DESTDIR"`


[repository docs]: 11pm-Repository-Format
[build configuration]: 11pm-Configuration-Format