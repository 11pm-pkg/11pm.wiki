All packages must have a unique, human-readable ID. This ID is derived from the
upstream project's path. This section describes how IDs should be formed. Apply
these rules top-down.

If the project has a central page with a common hosting service, use the URL to
that page. Examples are `www.gnu.org/software/gcc`, `github.com/11pm-pkg/11pm`,
and `github.com/libuv/libuv`. Do not use URLs that link to mirrors or otherwise
non-canonical pages.

Otherwise, use the URL to the project's canonical homepage.
An example is `lua.org`.

Some parts of the URL are usually stripped. The protocol is never included. If
the domain name begins with `www.`, then that is removed. Path sections named
`pub` are also stripped. For example `www.gnu.org/software/gcc` should instead
be `gnu.org/software/gcc`, and `www.kernel.org/pub/linux/kernel` becomes
`kernel.org/linux/kernel`.

If the path ends in something like a file extension, remove it. Also remove any
suffixes like `/index`, `/index.html`, `/default.php`, and the like. For example,
instead of `lua.org/index.html` you should use `lua.org`.

If the upstream project changes in such a way that a different ID might be
derived, use this new ID for future versions. The suggested practice is to
copy the definitions from the old ID to the new ID, leaving the old ID where
it is. If the new ID also comes with a purge of old versions, remove the
not-available versions from the new ID.