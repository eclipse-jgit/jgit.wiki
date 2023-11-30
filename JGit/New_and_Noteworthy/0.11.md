# Git Porcelain API Updates

More Git porcelain commands were added to the **org.eclipse.jgit.api**
package

-   `RevertCommand`
-   `CloneCommand`
-   `PullCommand` now supports rebase

# Features

## Support for self signed certificate (HTTPS)

Added possibility to disable ssl verification, just as is possible with
git using: `git config --global http.sslVerify false`

To enable the feature, configure **Window \> Preferences \> Team \> Git
\> Configuration** and add a new key/value: `http.sslVerify=false`

## Note Support

-   Merging of git notes was implemented

## Configuration

-   Support for system-wide git configuration was added

# Bugs Closed

[12 bugs and 4 enhancement
requests](https://bugs.eclipse.org/bugs/buglist.cgi?chfieldto=2011-02-10;query_format=advanced;chfield=bug_status;chfieldfrom=2010-12-18;chfieldvalue=resolved;resolution=FIXED;resolution=DUPLICATE;product=JGit;classification=Technology)
were closed

# Commits

[JGit 0.11 - commits in
gitweb](http://egit.eclipse.org/w/?p=jgit.git;a=shortlog;h=stable-0.11;hp=v0.10.1;opt=--no-merges)

