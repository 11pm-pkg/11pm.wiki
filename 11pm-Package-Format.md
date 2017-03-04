11pm is a _source-based_ package manager - that is, when a user wishes to
install a package, 11pm downloads the source and compiles it. In order to do
this, it needs to know where to get that source and how to compile it - this
is what the _package description_ does.

The purpose of the package description is to provide a reusable set of
instructions. The same description could be used by 11pm users on entirely
distinct distributions, and even by other package managers.

Note that package descriptions can't, by themselves, be synchronised with
a server. See the _[repository docs]_ for how to do this.

A _package_ is a directory containing a number of JSON files with specific
names. Files not recognised as a part of a package are completely ignored by
11pm (unless mentioned in one of the JSON files). They are described [below]
(#recognised-files).


Convenience tools
-----------------

There is also a tool to generate the JSON files from a single YAML file, using
an intuitive and more pleasant format with some super-useful extra features. It
is the recommended way to write package descriptions. The JSON format described
here is the one used directly by 11pm, since it is simpler to implement (and
probably less error-prone) as a whole.


Description policy
------------------

11pm is designed around ideas similar to libraries - stop rewriting the
build instructions for each package in each distribution, instead write
one set of instructions that everyone can use. For this reason, a package
description should never pass arguments to the build system (except those
required to comply with the fake-install strategy used by 11pm) or apply
patches.

If there is a particularly useful patch that you think important to include
(e.g. to remove bash-isms from configure scripts), you may include the patch
in the package directory. You must still refrain from trying to apply the
patch in your package description - leave that decision to the build
configurations.

11pm packages allow multiple versions to be specified for a package.
There is no way to specify which version of a packages is "stable" or
"recommended" - that is one of the roles of the _[build configuration]_.
A proper 11pm package will always specify all versions released (although
some delay is expected between an upstream version being released and the
package being updated).


Recognised files
----------------

There
are two types of files - one `package.json` file and many `version-*.json`
files. `package.json` gives general information relating to the package,
while `version-*.json` indicates how to build a particular version. Details
are given below.


### `package.json` ###

This file provides information about the package as a whole. It consists of a
JSON object, with the following structure. All properties are required.

- `"id"` (string): The unique ID for this package. See the [ID format]
  (11pm-ID-Format).
- `"name"` (string): This is a shorter, more user-friendly name for the package.
- `"info"` (object): Various package metadata.
  - `"homepage"` (string): The canonical HTTP homepage for the package.
  - `"summary"` (string): A short, one-sentence description of the package. It
    could easily be the first sentence of the description. It should fit within
    70 characters for comfortable display on an 80-wide terminal.
  - `"description"` (string): A long description of the package, usually one or
    two paragraphs. It could be the first one or two paragraphs of the README,
    however the only requirement is that it accurately represents the package.
- `"versions"` (array of strings): List of available versions. Each entry
  corresponds to one `version-*.json` file. It must be sorted in numerically
  ascending order - for example Node.js 4.7.0 comes before 6.0.0 (even though
  the former is more recent). Example: [ "1.0.0", "1.0.1", "1.1.0", "2.0.0" ]
  (note: do not include a leading 'v' as you might for a VCS tag).

<!--.... 1 ....... 2 ....... 3 ....... 4 ....... 5 ....... 6 ....... 7 ...5..-->

### `version-*.json` ###

Each of these files provides the information required by 11pm to build the
package. The `*` must be replaced with the exact string as found in the
`"versions"` array in `package.json`, e.g. `version-1.7.3.json`. It consists
of a JSON object, with the following structure. All properties are required,
unless otherwise marked.

- `"source"` (object): Information about the source archive. Only tarballs
  are supported, and only `.gz`, `.bz2`/`.bzip2`, and `.xz` compression methods
  should be used (no compression is also fine).
  - `"urls"` (array of strings): Fully-qualified URLs to download the archive
    from. They will be tried in order. See mirrors the note below for more
    details.
  - `"mirror-friendly"` (boolean, optional): Defaults to `true`. If the upstream
    host doesn't like people creating mirrors without permission, set this to
    false. See the mirror notes for behaviour. If you've got a package that
    _really_ needs to come from the correct source (e.g. ssl libraries, which
    can contain root certs), you can set this to the string "ABSOLUTELY_NOT",
    in which case no mirror will ever be tried.
- ...


Notes
-----

#### Mirrors ####

If the containing repository has a mirror registered to it, the protocol will be
stripped and the remaining section will be appended to the mirror URL. If the
mirror cannot provide the file, the original URL will be used.


[repository docs]: 11pm-Repository-Format
[build configuration]: 11pm-Configuration-Format