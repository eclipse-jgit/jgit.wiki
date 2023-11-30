# Histogram Diff

A new histogram diff algorithm derived from [Bram Cohen's Patience Diff
algorithm](http://bramcohen.livejournal.com/73318.html) has been
implemented which yields better readable diffs for real-world source
code diffs.

See the `HistogramDiff` class.

# HTTP basic and digest authentication

We natively support the HTTP basic and digest authentication methods by
setting the Authorization header.

See the `HttpAuthMethod` class.

# Performance: New IndexDiffFilter

The new IndexDiffFilter speeds up walking the working tree heavily. This
e.g. helps to bring up the commit dialog on large repositories much
faster.

See the `IndexDiffFilter` class.

# Git Porcelain API Updates

More Git porcelain commands were added to the **org.eclipse.jgit.api**
package

-   `CheckoutCommand`
-   `CherryPickCommand`
-   `CreateBranchCommand`
-   `DeleteBranchCommand`
-   `FetchCommand`
-   `InitCommand`
-   `ListBranchCommand`
-   `PullCommand`
-   `PushCommand`
-   `RebaseCommand`
-   `RenameBranchCommand`
-   `RmCommand`

# User Guide

The [User Guide](JGit/User_Guide "wikilink") has been enhanced.

# Bugs Closed

[31 JGit
Bugs](https://bugs.eclipse.org/bugs/buglist.cgi?chfieldto=2010-12-15;query_format=advanced;chfield=bug_status;chfieldfrom=2010-09-23;bug_status=RESOLVED;bug_status=CLOSED;resolution=FIXED;classification=Technology;product=JGit)
have been closed since 0.9

# Commits

[JGit 0.10 - commits in
gitweb](http://egit.eclipse.org/w/?p=jgit.git;a=shortlog;h=stable-0.10;hp=v0.9.3;opt=--no-merges)

