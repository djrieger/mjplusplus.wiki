# Git Hooks

##  Astyle pre-commit hook

By using the script `meta/astyle-pre-commit-hook.sh` one can have git run a style on all changed cpp and hpp files when committing automatically. 

In your mjplusplus repository, rename `.git/hooks/pre-commit.sample` to `pre-commit` and make this file executable. Then update its contents as follows

    #!/bin/sh

    meta/astyle-pre-commit-hook.sh

Make sure that `meta/astyle-pre-commit-hook.sh` is also executable and that astyle is in your PATH.

**Possible unresolved issues:**

1. When only changing the formatting of a file and committing, this will result in an empty commit since astyle changes the file to the version of the previous commit.

2. Staging hunks instead of whole files is a potential pitfall when doing hooked auto-formatting using astyle.