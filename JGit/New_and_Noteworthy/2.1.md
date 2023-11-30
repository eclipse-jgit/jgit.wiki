# Garbage Collector for FileRepositories

JGit now provides an implementation for git gc for FileRepositories.

# Updated Porcelain Commands

##

-   now supports "--squash" option

##

-   now passes modified files through result to the caller

# Command Line

-   new JGit command line command "show" for any object

# Performance improvements

-   performance of persisting Git index was improved
-   handling of index state after merge/cherry-pick/rebase was improved
    which improves performance

# Bug Fixes

[14 Bugs and 1 enhancement
requests](https://bugs.eclipse.org/bugs/buglist.cgi?list_id=1764539;resolution=FIXED;resolution=DUPLICATE;classification=Technology;chfieldto=2012-09-20;query_format=advanced;chfield=bug_status;chfieldfrom=2012-06-07;bug_status=RESOLVED;bug_status=VERIFIED;bug_status=CLOSED;component=JGit;product=JGit)
were closed

