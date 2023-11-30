# JGit

## New Features

-   Bundle `org.eclipse.jgit.ssh.apache`: supports the
    [ProxyJump](https://man.openbsd.org/ssh_config#ProxyJump) directive
    in the SSH configuration file `~/.ssh/config`. This is useful to
    access git repositories behind a bastion server or jump host. The
    configuration must be done in `~/.ssh/config`; there is no API for
    this.
-   Support for git configs
    [`http.userAgent`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-httpuserAgent)
    and
    [`http.extraHeader`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-httpextraHeader).
    The values are limited to 7-bit ASCII.

## Other Changes

The complete list of new features and bug fixes is available in the
[release
notes](https://projects.eclipse.org/projects/technology.jgit/releases/5.10.0/).

# Contributors

The following 15 developers worked on this release:\n

Alexa Panfil, Christian Halstrick, David Ostrovsky, James Wynn, Jason
Yeo, John Dallaway, Jonathan Tan, Lee Worrall, Marco Miller, Matthias
Sohn, Nail Samatov, Petr Hrebejk, Terry Parker, Thomas Wolf, Yunjie Li
