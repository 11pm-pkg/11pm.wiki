Many files used by 11pm should be kept in sync with a remote server. This is
done via the _repository_ mechanism.

A _repository_ is simply a directory. It nearly always contains files, but 
isn't required to. 11pm deals with a _local copy_, which exists on the current
machine. The files in the _local copy_ are kept in sync with some _remote_,
using some _update method_. 11pm implicitly uses some files, ignoring any
that it doesn't recognise.

Okay, that was a lot of terms. Let's break it down.


_Remote_
--------

The remote is some directory (usually on some remote server, though not
necessarily always) that acts as the source of a 11pm _repository_. It may be
stored as a file-system directory, but more often it is a git repository or
tarball. The remote is updated at the whims of the _repository maintainers_
(the people who run that repository), with the intent that anyone using that
repository recieves these updates.


_Local copy_
------------

The local copy is a directory inside a 11pm root (as a direct child of the
directory `.../11pm/repositories`) that contains a copy of the files from
some remote. An updated copy of the files can be periodically retrieved from
the remote using some _update method_.


_Update method_
---------------

The update method is a system by which a local copy is bought up to date with
a remote. Following is a list of available update methods (with the preferred
being _git_).

- Symlink - the local copy is just a symlink to some other directory. No
  actual update process is necessary; 11pm will automatically use the contents
  of the other directory. Note that if the other directory contains some update
  method, 11pm _will not_ run it from the symlink.
- Git - the local copy is a checked-out git repository (containing a `.git`
  directory). It should currently have a branch checked out, and this branch
  should be tracking the correct remote branch. When 11pm tries to update this
  repository, it will perform a `git pull`. Note that, since _git workdirs_
  behave just like a normal git checkout, they are also supported (and a
  preferred system to symlinks).
- Script - a file named `UPDATE` (potentially with some extension, e.g. `.sh`
  or `.py`) is present in the repository, and marked as executable. An optional
  file `UPDATE_DEPENDENCIES` can be used to specify that some extra packages
  must be installed before the `UPDATE` script will work properly. The `UPDATE`
  script should somehow adjust the local copy to match the current state of
  the remote. If this script exits with a non-zero status, then the local
  copy is considered broken and will not be used until the `UPDATE` script is
  run again successfully.
- None - the local copy is never automatically updated.


_Repository_
------------

At its simplest, a repository is simply a directory, containing nothing. This
is not terribly useful, though; so a repository usually contains some files.
11pm will automatically use some of these files, and ignore any it doesn't
recognise.

The most immediately obvious use for a repository is for distributing package
descriptions. In fact, this is the only way for 11pm to automatically find a
package, and so many users may find it useful to keep a personal repository
to build yet-unavailable packages.

When trying to find a package, 11pm will look amongst all repositories for the
directory `<repository>/packages/<id>/`, where `id` is the full package ID
(e.g. `<repository>/packages/github.com/11pm-pkg/11pm/`). Consequently, the
`packages` directory contains many levels of subdirectories. The directory
found must contain all the files necessary to describe the package according
to the [packages format](11pm-Package-Format).

A repository is also useful for distributing build configurations. This way,
the same configurations can be shared among multiple computers, and 11pm could
theoretically support a proper, public Linux distribution.

When building a package, 11pm will look amongst all repositories for the
directory `<repository>/configurations/<id>/`, where `id` is the full package
ID (e.g. `<repository>/configurations/github.com/11pm-pkg/11pm/`). This has the
same structure and consequences as the `packages` directory. If found, it
should contain all the files necessary for describing what build configurations
to use according to the [configurations format](11pm-Configurations-Format).

If there are any other files relevant to using 11pm on a particular system,
they can also be distributed using the repository system. Note, however, that
11pm will ignore any files it doesn't recognise - you will need to write your
own software to make use of these files.
