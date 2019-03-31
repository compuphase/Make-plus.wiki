The "common sense" argument is that it avoids confusion. The name `ifdef` implies "if defined", it's illogical to give it the semantics of "if not empty".

The practical argument is that there already is a simple way to check whether a macro is non-empty, with `ifneq`. If `ifdef` checks for non-emptiness too, however, there is no straightforward way check whether a macro or variable is `defined`. (Note: you can do it with the `origin` function end compare the result with `undefined`.)

GNU Make's original semantics of `ifdef` is listed as a "gotcha" in many of the books and articles, especially because the `ifdef`s often test for macros set on the command line, or stored as an environment variable. The "Unix Haters Handbook" _rightfully_ makes fun of it. I acknowledge that GNU Make has kept the "if not empty" semantics for the sake of backward compatibility, but consider that only a small minority of makefiles require the `empty == undefined` equivalence, and those are easily adapted.
