GNU Make was of course focused on the GNU compiler collection and other developer tools of the GNU project. It makes sense to tune Make to optimally support the affiliated software.

For cross-platform development, or development of embedded software, things may be different. A different compiler may be needed than the compiler GCC compiler. And even if the GCC compiler is used, many of the flags for the architecture and compile and link options are different than the default. It is easy to redefine variables and pattern rules in a `Makefile`, but having built-in defaults which you then must override, is not helpful at all. Contrariwise, in fact: if you forget to redefine a variable, you get the incorrect default, whereas you would get a warning message for an undefined variable if there had not been built-in defaults.

An alternative workflow is one where each `Makefile` explicitly includes a configuration file, one that is specific for the project. It may be a matter of preference whether to use project-specific configuration files, or a single “built-in” configuration for everything. By moving the built-ins to a separate file, you can choose which way suits your need best.

Several configuration files are included in the project, see the [configfiles folder](https://github.com/compuphase/Make-plus/tree/main/configfiles). For GCC under Linux, you can rename `[make_gcc.conf](https://github.com/compuphase/Make-plus/blob/main/configfiles/make_gcc.conf)` to `make.conf` and store it in `/etc`.

Per project, you can overrule defaults as well: when you store a `make.conf` alongside the `Makefil]e`, this local configuration is used instead of the global settings.

The [manual](https://github.com/compuphase/Make-plus/blob/main/doc/Make%2B.pdf) has more on the configuration files.