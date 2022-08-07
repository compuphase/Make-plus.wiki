Every book  on GNU Make that I have read so far, is quick to point out that indenting recipes with spaces is a common error. The source code of GNU Make has a comment calling it one of the most frequent errors in makefiles. The problem is, though, that a TAB and a sequences of spaces look exactly the same in a programmer's editor.

There never was a good reason for the TAB-indent rule. [Wikipedia](https://en.wikipedia.org/wiki/Make_(software)) has this quote by Stuart Feldman (the developer of the original Make)
>Why the tab in column 1? Yacc was new, Lex was brand new. I hadn't tried either, so I figured this would be a good excuse to learn. After getting myself snarled up with my first stab at Lex, I just did something simple with the pattern newline-tab. It worked, it stayed. And then a few weeks later I had a user population of about a dozen, most of them friends, and I didn't want to screw up my embedded base. The rest, sadly, is history.
><br/>Stuart Feldman in "The Art of Unix Programming", Eric S. Raymond, 2003.

Yet, there was never a good reason to *not* fix this. Allowing indentation by spaces as well as by a TAB keeps backward compatibility and solves one of the most frequent gripes about Make.

As to the reason for four spaces (or more), that is arbitrary. Opus Make is happy with only a single space, but an unequivocal indent is more in the spirit of Make. The macro `.RECIPEINDENT` allows you to set the minimum indent, if you prefer a different indentation level. You can add this macro in the [configuration file](https://github.com/compuphase/Make-plus/wiki/Rationale-for-a-configuration-file) to make it a new global default, or add it on top a a makefile.

## Notes
* If you must run a program called "define" or "endef" in a canned recipe, you will need to wrap that program in a variable (a `define` or `endef` keyword is no longer handled differently when it is prefixed by a TAB instead of by white-space).
* Variable definitions are not supported in rule context, but rule context ends only when a variable definition (or a pseudo-target) is not indented (by at least 4 spaces). Hence, the first variable definition that follows a recipe should not be indented.