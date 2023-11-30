# JGit

## Shallow Clone and Fetch

The following methods were added to CloneCommand and FetchCommand to
tell the server that the client doesn't want to download the complete
history

-   setDepth supporting fetch option
    [--depth](https://git-scm.com/docs/git-fetch#Documentation/git-fetch.txt---depthltdepthgt)
-   setShallowSince supporting fetch option
    [--shallow-since](https://git-scm.com/docs/git-fetch#Documentation/git-fetch.txt---shallow-sinceltdategt)
-   addShallowExclude supporting fetch option
    [--shallow-exclude](https://git-scm.com/docs/git-fetch#Documentation/git-fetch.txt---shallow-excludeltrevisiongt)

## Other Changes

The complete list of new features and bug fixes is available in the
[release
notes](https://projects.eclipse.org/projects/technology.jgit/releases/6.3.0/).

# Contributors

The following 15 developers worked on this release:\n

Andrey Loskutov, David Ostrovsky, Dmitrii Filippov, Eric Steele, Han-Wen
Nienhuys, Ivan Frade, Jonathan Nieder, Luca Milanesio, Matthias Sohn,
Nitzan Gur-Furman, Robin Müller, Ronald Bhuleskar, Simeon Andreev, Terry
Parker, Thomas Wolf
