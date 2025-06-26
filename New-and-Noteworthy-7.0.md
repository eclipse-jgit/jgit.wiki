# JGit

## Features

- Read support for git worktrees where a repository has multiple workingtrees which can be checked out on different versions

## Breaking Changes

- Update jakarta.servlet:jakarta.servlet-api to 6.1.0
- Update minimum Java version to 17
- Refactored signing API to enable other signing mechanisms beyond GPG
    - Bundle `org.eclipse.jgit.gpg.bc` no longer registers the `BouncyCastleProvider` security provider by default; see [issue #33](https://github.com/eclipse-jgit/jgit/issues/33). If you need it, for instance for AES/OCB support for some encrypted GPG private keys, register it yourself, for instance like [EGit does](https://github.com/eclipse-egit/egit/blob/42fa76d6ee70c8de38d3bacbf9011ec8b4949921/org.eclipse.egit.core/src/org/eclipse/egit/core/RepositoryInitializer.java#L77-L82).
- API cleanup removing deprecated methods

## Other Changes

The complete list of new features and bug fixes is available in the
[release notes](https://projects.eclipse.org/projects/technology.jgit/releases/7.0.0).

# Contributors

The following 14 developers worked on this release:

Antonin Delpeuch, Daniele Sassoli, David Ostrovsky, granny, Ivan Frade, Janne Valkealahti, Kaushik Lingarkar, Laura Hamelin, Luca Milanesio, Matthias Sohn, Max Haslbeck, Sam Delmerico, Sergey Zakharov, Thomas Wolf
