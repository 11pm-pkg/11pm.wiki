11pm is a _source-based_ package manager - that is, when a user wishes to
install a package, 11pm downloads the source and compiles it. In order to do
this, it needs to know where to get that source and how to compile it - this
is what the _package description_ does.

The purpose of the package description is to provide a reusable set of
instructions. The same description could be used by 11pm users on entirely
distinct distributions, and even by other package managers.

Note that a conforming package description does not contain information on
what options to use when building a package - that is the role of the _build
configuration_. The package description does not define any way to keep itself
in sync with some server - see the [repository docs].

[repository docs]: 11pm-Repository-Format

<!--.... 1 ....... 2 ....... 3 ....... 4 ....... 5 ....... 6 ....... 7 ......-->