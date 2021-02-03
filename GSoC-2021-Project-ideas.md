- [Fortran Standard Library (stdlib)](#fortran-standard-library-stdlib)
  - [Strings](#strings)
  - [Containers](#containers)
  - [OS Integration: filesystem](#os-integration-filesystem)
  - [OS Integration: subprocesses](#os-integration-subprocesses)
- [Fortran Package Manager (fpm)](#fortran-package-manager-fpm)
  - [Local package registry](#local-package-registry)
  - [Version constraint resolution](#version-constraint-resolution)
  - [Preprocessor support](#preprocessor-support)
  - [Extended Testing Support](#extended-testing-support)
  - [Source Code Distribution with Foreign Build Systems](#source-code-distribution-with-foreign-build-systems)
  - [Standard Conformance Suite](#standard-conformance-suite)
- [LFortran Compiler](#lfortran)
- [FORD](#ford)
  - [Maintenance of the FORD project](#maintenance-of-the-ford-project)
  - [Use fpm package manifest as project file](#use-fpm-package-manifest-as-project-file)


## Fortran Standard Library ([stdlib](https://github.com/fortran-lang/stdlib))

### Strings

Related issues: 
[stdlib#69](https://github.com/fortran-lang/stdlib/issues/69),
[stdlib#241](https://github.com/fortran-lang/stdlib/issues/241),
[stdlib#268](https://github.com/fortran-lang/stdlib/issues/268)

Prior work:
- [iso_varying_string by Rich Townsend](http://www.astro.wisc.edu/~townsend/static.php?ref=iso-varying-string)
- [iso_varying_string by Brad Richardson](https://gitlab.com/everythingfunctional/iso_varying_string)
- [ftlString with Python string like API](https://github.com/SCM-NV/ftl/blob/master/src/ftlString.F90)

WIP:
- [stdlib#269](https://github.com/fortran-lang/stdlib/issues/269): String list

### Containers

Potential related issues:
- [stdlib#27](https://github.com/fortran-lang/stdlib/issues/27): Define a base user class to support ADTs, sorting
- [stdlib#68](https://github.com/fortran-lang/stdlib/issues/68): Linked list

### OS integration: filesystem

Cross-platform solution for file system operations.

Related issues:
- [stdlib#201](https://github.com/fortran-lang/stdlib/issues/201): File system operations
- [stdlib#220](https://github.com/fortran-lang/stdlib/issues/220): API for file system operations, directory manipulation

WIP implementation:
- [stdlib_os](https://github.com/MarDiehl/stdlib_os)


### OS integration: subprocesses

Cross-platform solution to abstract POSIX and Windows API for creating subprocesses.

Related issues:
- [stdlib#22](https://github.com/fortran-lang/stdlib/issues/22): Interface to POSIX I/O API
- [stdlib#308](https://github.com/fortran-lang/stdlib/issues/308): Subprocesses and Multiprocessing

Discourse thread:
- [Ideas for command module](https://fortran-lang.discourse.group/t/ideas-for-command-module/439)


## Fortran Package Manager ([fpm](https://github.com/fortran-lang/fpm))

### Local package registry

Provide the infrastructure to support a (local) package registry with fpm for managing dependencies.

- define the manifest syntax to use dependencies from a registry
- implement support for looking up and loading a (local) registry
- allow fpm to manage a local registry by fetching it from a remote registry

Related issues:
- [fpm#321](https://github.com/fortran-lang/fpm/issues/321): Implement support for a local registry
- [fpm#35](https://github.com/fortran-lang/fpm/issues/35): Full package registry


### Version constraint resolution

Aim of this project is to implement version constraint resolution in the dependency tree of an fpm project.

Libraries:

- [libsolv](https://github.com/openSUSE/libsolv):
  interface via `iso_c_binding` as separate fpm package

Different version matching syntax available:

- [conda](https://docs.conda.io/projects/conda-build/en/latest/resources/package-spec.html#package-match-specifications)
- [npm](https://docs.npmjs.com/about-semantic-versioning/)
- [cargo](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html)


### Preprocessor support

Support for preprocessors which are not built-in to the compiler should be provided by fpm.
A manifest syntax should be developed and implemented as additional (optional) step in the fpm build backend.

The package manifest preferably allows to:

- quickly select established preprocessors (fypp, fpp, ...)
- define preprocessor variables in a preprocessor independent way
- define a custom preprocessor
- select the file suffixes to be preprocessed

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

Related issues:
- [fpm#179](https://github.com/fortran-lang/fpm/issues/179): Testing with fpm test

Related discussions:
- [fpm#328](https://github.com/fortran-lang/fpm/discussions/328): Example which requires external data


### Source Code Distribution with Foreign Build Systems

Aim of this project is to enable fpm to create source code distributions of itself that can be bootstrapped without fpm.

- allow fpm to generate source code distributions with non-fpm build systems
- generated source code distribution should allow to build fpm project without fpm, git or internet access
- potential third-party build systems are CMake and meson
- allows easier distribution and packaging of fpm via various packaging ecosystems

Mentors: Sebastian Ehlert ([@awvwgk](https://github.com/awvwgk))

Related issues:
- [fpm#69](https://github.com/fortran-lang/fpm/issues/69): Have CMake and Make backends
- [fpm#70](https://github.com/fortran-lang/fpm/issues/70): Have a Conda backend


### Standard Conformance Suite

Aim is to provide an fpm package or a functionality in fpm to check for standard conformance of a compiler.

Prior work:
- [fortran-compiler-tests](https://github.com/nncarlson/fortran-compiler-tests)
- [flibs chkfeatures](https://sourceforge.net/p/flibs/svncode/HEAD/tree/trunk/chkfeatures/)
- [Defunct](https://github.com/sourceryinstitute/Defunct)


## [LFortran](https://gitlab.com/lfortran)


## [FORD](https://github.com/Fortran-FOSS-Programmers/ford)

### Maintenance of the FORD project

- check and organize the issue tracker
- sort and review pull request
- ping pull request authors and merge patches

### Use fpm package manifest as project file

- extract meta data from fpm.toml file instead of FORD project file