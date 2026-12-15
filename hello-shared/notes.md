 ## Toolchain used

 `aarch64--glibc--stable-2026.08-1`

 ## Build commands

 ```Bash
 make clean && make all
 ```

 ## Runtime-loader choice

I prefer using the `$ORIGIN` approach, as it eliminates the need to specify `LD_LIBRARY_PATH` every time the program is run.

 ## Problems solved

There were no problems to solve, except git homework organization (e.g. which tag name, branch name etc)