# JGit

## Features

- Set core.ignorecase in new repositories on case-insensitive FS
- ObjectChecker: Add newBlobObjectChecker(long) with blob size
- ObjectFormat: throw for unknown object formats
- ObjectFormat: enum to support different hashes
- Support configurable default ref storage format
- Add explicit ref storage format selection for repository creation
- pgm: Run post-receive hook in receive-pack
- Blame: Support BlameCache with ignoreRevs
- MidxPackFilter: Support a midx chain per source
- Config: support commitgraph.changedPathsVersion config

## Performance Improvements

- TreeWalkConnectivityChecker: Reuse reader, report task, skip same roots
- Pack: Buffer and close stream in #objectSizeIndex
- MultiPackIndexLoader: Buffer file stream in #open(File)
- DfsPackFile: Use buffered channels to read midx and objsize index
- DfsPackFileMidxSingle: Jump to position instead of reading full stream
- MidxMetadataReader: Buffer file stream in #read(File)
- Pack: Buffer and close stream in #objectSizeIndex
- RevCommit: Do not read the object if it is in commit-graph
- PackReverseIndexComputed: Replace per-bucket insertion sort with IntList.sort
- DfsInserter: Reuse ObjectReader when checking for existing objects
- pgm: Enable compact object headers in CLI launchers
- Sometimes skip repack in PackedBatchRefUpdate
- RevCommit: Do not read the object if it is in commit-graph

## Security Fixes

- RefUpdate: reject a symref target that is not a valid ref name
- FetchHeadRecord: skip a record with an unsafe source name
- Submodule{Add,Update}Command: reject checkout paths entering .git
- RepoCommand: confine manifest includes and validate bare URLs 
- [vulnerability-reports/404](https://gitlab.eclipse.org/security/vulnerability-reports/-/work_items/404) RepoCommand: reject manifest submodule paths escaping the work tree

## Other Changes

The complete list of new features and bug fixes is available in the
[release notes](https://projects.eclipse.org/projects/technology.jgit/releases/8.0.0).

# Contributors

The following 23 developers worked on this release:
Adithya Chakilam,
Aditya Anikam,
Ajay Gupta,
Antonio Barone,
Brocod Zhang,
David Ostrovsky,
Enrico Mrass,
Ewout Maertens,
Federico Jeanne,
Florian Schwabe,
Fredrik Medley,
Ivan Frade,
Jackson Toeniskoetter,
Kaushik Lingarkar,
Lars Vogel,
Luca Milanesio,
Lukas Puehringer,
Martin Fick,
Matthias Bläsing,
Matthias Sohn,
Nasser Grainawi,
Ravi Mistry,
Thomas Wolf