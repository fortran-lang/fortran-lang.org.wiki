# GSoC 2021 Project Ideas

## Fortran Standard Library (stdlib)

### Strings

Related issues: 
[stdlib#69](https://github.com/fortran-lang/stdlib/issues/69),
[stdlib#241](https://github.com/fortran-lang/stdlib/issues/241),
[stdlib#268](https://github.com/fortran-lang/stdlib/issues/268)

WIP:
[stdlib#269](https://github.com/fortran-lang/stdlib/issues/269)

### Containers

Potential related issues:
[stdlib#27](https://github.com/fortran-lang/stdlib/issues/27),
[stdlib#68](https://github.com/fortran-lang/stdlib/issues/68)

### OS integration: filesystem

Cross-platform solution for file system operations.

Related issues:
[stdlib#201](https://github.com/fortran-lang/stdlib/issues/201),
[stdlib#220](https://github.com/fortran-lang/stdlib/issues/220)

WIP implementation: [stdlib_os](https://github.com/MarDiehl/stdlib_os)


### OS integration: subprocesses

Cross-platform solution to abstract POSIX and Windows API for creating subprocesses.

Related issues:
[stdlib#22](https://github.com/fortran-lang/stdlib/issues/22),
[stdlib#308](https://github.com/fortran-lang/stdlib/issues/308)

Discourse thread: https://fortran-lang.discourse.group/t/ideas-for-command-module/439


## Fortran Package Manager (fpm)

### Local package registry

Related issues: [fpm#321](https://github.com/fortran-lang/fpm/issues/321) [#35](https://github.com/fortran-lang/fpm/issues/35)


### Version constraint resolution

Aim of this project is to implement version constraint resolution in the dependency tree of an fpm project.

Libraries:

- [libsolv](https://github.com/openSUSE/libsolv):
  interface via `iso_c_binding` as separate fpm package

Different version matching syntax available:

- [conda](https://docs.conda.io/projects/conda-build/en/latest/resources/package-spec.html#package-match-specifications)
- [npm](https://docs.npmjs.com/about-semantic-versioning/)


### Preprocessor support

Support for preprocessors which are not built-in to the compiler should be provided by fpm.
A manifest syntax should be developed and implemented as additional (optional) step in the fpm build backend.

The package manifest preferably allows:

- to quickly select established preprocessors (fypp, fpp, ...)
- to define preprocessor variables in a preprocessor independent way
- to define a custom preprocessor
- to select the file suffixes to be preprocessed

Selection of preprocessing should happen on per project basis, *i.e.* multiple preprocessors might be required.
The preprocessor is usually external to fpm and fpm must be able to report useful errors for missing preprocessors.

Related issues:

- [fpm#78](https://github.com/fortran-lang/fpm/issues/78): support for third-party preprocessors (_e.g._ *fypp*)

- [fpm#308](https://github.com/fortran-lang/fpm/issues/308): Fortran-based smart code generation in *fpm*


### Extended Testing Support

Aim of this project is it to create a manifest specification to provide defaults to executable targets in fpm projects.
Information can be passed as environment variables, command line arguments or as runner.

- programs should have a way to find resources of which the relative position within the project source directory is known
- the current binary directory to access other targets within a project
- default runners like mpirun/cafrun or scripts from test frameworks should be usable to launch programs
- a general syntax to define environment variables and command line arguments should be defined

Some features should be implemented directly in fpm, while more elaborated functionality could be implemented in a separate fpm package as offical fortran-lang fpm package.

Mentors: Sebastian Ehlert ([@awvwgk](https://github.com/awvwgk))

Related issues: [fpm#179](https://github.com/fortran-lang/fpm/issues/179)

Related discussions: [fpm#328](https://github.com/fortran-lang/fpm/discussions/328)


### Source Code Distribution with Foreign Build Systems

Aim of this project is to enable fpm to create source code distributions of itself that can be bootstrapped without fpm.

- allow fpm to generate source code distributions with non-fpm build systems
- generated source code distribution should allow to build fpm project without fpm, git or internet access
- potential third-party build systems are CMake and meson
- allows easier distribution and packaging of fpm via various packaging ecosystems

Mentors: Sebastian Ehlert ([@awvwgk](https://github.com/awvwgk))

Related issues:
[fpm#69](https://github.com/fortran-lang/fpm/issues/69),
[fpm#70](https://github.com/fortran-lang/fpm/issues/70)


### Standard Conformance Suite

## LFortran

## Other
