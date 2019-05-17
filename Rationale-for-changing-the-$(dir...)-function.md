There is a dilemma in the makefile syntax:
1. Lists (e.g. of path names) are strings where the elements are separated with a space.
1. The space is also a valid character in a filename, spaces in a filename must therefore be escaped with a backslash.
1. Microsoft Windows uses the backslash as the directory separator in path names.

Now consider the following definitions, of a filename "led clock" in the (relative) path "application" and a file called "boot.c" in the path "devices\cortex m0":
```make
SRCS = application\led\ clock.c devices\cortex\ m0\boot.c
DIRS = $(dir $(SRCS))
```

If the `$(dir...)` function would keep the trailing directory separator (as is how it is documented in the official GNU Make manual), the result would be:
```
application\ devices\cortex\ m0\
```
As is apparent, the backslash that follows "application" is now interpreted as an escaped space. (Note that the `$(dir...)` function in the official GNU Make does not support escaped space characters, and it will give a different, and unsuable, result).

There are a few ways to avoid this inconsistency. All have their drawbacks. I chose to strip the trailing directory separator from each directory. Therefore, when you run this in Make+, DIRS is actually set to:
```
application devices\cortex\ m0
```
The advantage of this method is that it makes the result of `$(dir...)` consistent with that of `$(abspath...)`, `$(realpath...)` and `$(@D)`. The drawback is that `$(dir...)` is not backward compatible with the official GNU Make.
