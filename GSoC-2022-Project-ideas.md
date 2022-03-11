# Introduction

Welcome to the Fortran-Lang ideas page for contributors applying for Google Summer of Code (GSoC).
If you are interested in applying for GSoC, see the
[Contributor Instructions](https://github.com/fortran-lang/fortran-lang.org/wiki/GSoC-2022-Contributor-Instructions)
for more information on how to apply.

The list here is based on priorities identified by Fortran-Lang contributors and should inform you
about the state and direction of each project. If you are interested in an idea on this page, please
contact us on our [Discourse](https://fortran-lang.discourse.group/c/gsoc-2022)
to ask any questions and get the latest information about the project idea.
Please read the existing discussion(s) in any linked issues.

The project ideas on this page are grouped by the repository.
Please familiarize yourself with each repository before exploring the ideas here.

We are not limited to the project ideas listed on this page.
If you have your own project idea that is not listed here, let us know.

Contacts for prospective mentors: [Mentors list](https://github.com/fortran-lang/fortran-lang.org/wiki/GSoC-2022-Mentors)

# Fortran Package Manager ([fpm](https://github.com/fortran-lang/fpm))

## Version constraint resolution

The current decentralized package system in fpm allows dependencies to be fetched via a git repository URL. As part of this, a git tag or commit can be given to require a specific version of a dependency. There is however no way of specifying version compatibility requirements (_e.g._ `>= 1.0.0, <2.0.0`) and no way to resolve such requirements across a dependency tree.

This project will involve:

- Defining a manifest syntax for version compatibility matching
- Implementing support in fpm for solving a set of version compatibility constraints

A possible approach would be to interface with an existing satisfiability solver such as:

- [libsolv](https://github.com/openSUSE/libsolv):
  interface via `iso_c_binding` as a separate fpm package

__See also:__ existing options for version matching syntax:

- [conda](https://docs.conda.io/projects/conda-build/en/latest/resources/package-spec.html#package-match-specifications)
- [npm](https://docs.npmjs.com/about-semantic-versioning/)
- [cargo](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html)

__Expected outcomes:__ Implemented a working version constraint mechanism in fpm

__Skills preferred:__ Fortran programming, experience with one or more build systems

__Difficulty:__ intermediate, 350 hours

__Mentors:__
Brad Richardson ([@everythingfunctional](https://github.com/everythingfunctional)),
Sebastian Ehlert ([@awvwgk](https://github.com/awvwgk))

## Local package repository

Fpm currently supports decentralized package dependencies whereby dependencies are specified without a central registry.
A long-term goal for Fortran-Lang is to host a community-supported registry of fpm packages and for fpm to support interfacing with this and other registries to simplify dependency management.

This project idea aims to accomplish a major step towards a central package registry by implementing support in fpm for a locally hosted package registry.
In particular, this project will entail:

- Defining the manifest syntax to use dependencies from a registry
- Implementing support for looking up and loading a (local) registry
- Allowing fpm to manage a local registry by fetching it from a remote registry

__Related issues:__
- [fpm#321](https://github.com/fortran-lang/fpm/issues/321): Implement support for a local registry
- [fpm#35](https://github.com/fortran-lang/fpm/issues/35): Full package registry

__See also:__
- [fpm-registry](https://github.com/fortran-lang/fpm-registry): Prototype central registry
- [fpm-search](https://github.com/urbanjost/fpm-search): fpm app for searching the registry for fpm packages

__Expected outcomes:__ Implemented a repository of fpm packages as a service 

__Skills preferred:__ Fortran programming, experience using fpm and one or more package managers

__Difficulty:__ intermediate, 350 hours

__Mentors:__
Laurence Kedward ([@lkedward](https://github.com/lkedward)),
Brad Richardson ([@everythingfunctional](https://github.com/everythingfunctional)),
Milan Curcic ([@milancurcic](https://github.com/milancurcic))

## fpm-ize the Fortran ecosystem

Research the Fortran library and application ecosystem (on GitHub and beyond)
and collaborate with package maintainers on making their package fpm-compatible.
In this project, the contributor and mentor would research and identify a limited
number of Fortran packages that would be feasible to make compatible with fpm,
and that would have a relatively high impact.
This project will focus on social aspects of open source and allow the contributor
to build their skills around interacting with other open-source projects and communities.

__Expected outcomes:__ Few or more large Fortran packages have been brought to the fpm ecosystem 

__Skills preferred:__ Fortran programming

__Difficulty:__ easy, 175 hours

__Mentors:__
Milan Curcic ([@milancurcic](https://github.com/milancurcic))

## Preprocessor support

Adding support for both built-in compiler preprocessors and external third-party preprocessors is important for fpm due to the additional flexibility they provide when building complex packages.
In particular, the Fortran-lang [stdlib](https://github.com/fortran-lang/stdlib) project exploits the powerful [fypp](https://github.com/aradi/fypp) preprocessor for code generation and we intend for stdlib to eventually be compatible as an fpm package.

This project will require:

- Implementing a manifest syntax for defining preprocessor variables in a preprocessor-independent manner
- Passing defined preprocessor variables to built-in preprocessors if necessary
- Defining a manifest syntax for specifying a third-party preprocessor and the corresponding file suffixes
- Modifying fpm to optionally invoke a third-party preprocessor before compiling sources

Third-party preprocessors should be specified on a per-project basis, _i.e._ multiple preprocessors might be required, and fpm should be able to report useful errors for missing third-party preprocessors.

__Related issues:__
- [fpm#78](https://github.com/fortran-lang/fpm/issues/78): support for third-party preprocessors (_e.g._ fypp)
- [fpm#308](https://github.com/fortran-lang/fpm/issues/308): Fortran-based smart code generation in fpm

__Expected outcomes:__ fpm has a working preprocessing capability

__Skills preferred:__ Fortran, C, or Python programming, experience using one or more preprocessors

__Difficulty:__ easy, 175 hours

__Mentors:__ 
Laurence Kedward ([@lkedward](https://github.com/lkedward)),
Milan Curcic ([@milancurcic](https://github.com/milancurcic)),
Jeremie Vandenplas ([@jvdp1](https://github.com/jvdp1))

## Extended Testing Support

The aim of this project is to create a manifest specification to provide defaults to executable targets in fpm projects.
Information can be passed as environment variables, command-line arguments or as a runner.
Desired features include:

- Programs should have a way to find resources of which the relative position within the project source directory is known.
- The current binary directory to access other targets within a project.
- Default runners like `mpirun`/`cafrun` or scripts from test frameworks should be usable to launch programs.
- A general syntax to define environment variables and command-line arguments should be defined.

Some features should be implemented directly in fpm, while more elaborated functionality could be implemented in a separate fpm package as an official Fortran-lang fpm package.

__Related issues:__
- [fpm#179](https://github.com/fortran-lang/fpm/issues/179): Testing with fpm test

__Related discussions:__
- [fpm#328](https://github.com/fortran-lang/fpm/discussions/328): Example which requires external data

__Expected outcomes:__ fpm has broader and deeper testing functionality

__Skills preferred:__ Fortran programming and writing unit tests

__Difficulty:__ easy, 175 hours

__Mentors:__
Sebastian Ehlert ([@awvwgk](https://github.com/awvwgk)),
Brad Richardson ([@everythingfunctional](https://github.com/everythingfunctional))

## Source Code Distribution with Foreign Build Systems

The aim of this project is to enable fpm to create source code distributions of itself that can be bootstrapped without fpm.
Desired features include:

- Allow fpm to generate source code distributions with non-fpm build systems.
- Generated source code distribution should allow to build fpm project without fpm, git or internet access.
- Potential third-party build systems are CMake and Meson.
- Allow easier distribution and packaging of fpm via various packaging ecosystems.

__Related issues:__
- [fpm#69](https://github.com/fortran-lang/fpm/issues/69): Have CMake and Make backends
- [fpm#70](https://github.com/fortran-lang/fpm/issues/70): Have a Conda backend

__Expected outcomes:__ fpm can generate source code distributions of packages that can be build using CMake and/or Meson.

__Skills preferred:__ Fortran programming, experience using one or more build systems

__Difficulty:__ intermediate, 175 hours

__Mentors:__ 
Sebastian Ehlert ([@awvwgk](https://github.com/awvwgk)),
Laurence Kedward ([@lkedward](https://github.com/lkedward))

## Standard Conformance Suite

Fortran compilers' support for ISO Fortran standards generally lag the publication of the standard by
several years or longer.  Fortran consultants Ian Chivers and Jane Sleightholme periodically publish
a [paper](https://dl.acm.org/doi/10.1145/3432987.3432991) containing a table detailing the standard
features supported by 10 compilers.  Gathering the tabulated data requires a considerable amount of
effort on the part of the authors and the compiler developers.  The chosen venue for publishing the 
table also puts it behind a paywall: access requires a subscription to ACM SIGPLAN Fortran Forum.
The project will automate the generation of the table, make it more detailed and empower the community to contribute to
by submitting small tests to an open-source conformance test suite.

__Prior work:__
- [fortran-compiler-tests](https://github.com/nncarlson/fortran-compiler-tests)
- [flibs chkfeatures](https://sourceforge.net/p/flibs/svncode/HEAD/tree/trunk/chkfeatures/)
- [Defunct](https://github.com/sourceryinstitute/Defunct)
- [Fortran Testsuite Proposal](https://github.com/j3-fortran/fortran_proposals/issues/57)

__Expected outcomes:__ A comprehensive test suite that generates a report of standard conformance for any Fortran compiler.
The suite is not expected to be 100% complete by the end of the project, but should be significant in terms of standard coverage.

__Skills preferred:__ Fortran programming, experience reading and interpreting the Fortran Standard, and writing tests

__Difficulty:__ advanced, 350 hours

__Mentors:__
Damian Rouson ([@rouson](https://github.com/rouson)),
Arjen Markus ([@arjenmarkus](https://github.com/arjenmarkus)),
Ondřej Čertík ([@certik](https://github.com/certik))

## Support for C++

Enabling fpm to compile C++ projects would make a whole number of projects available in the Fortran ecosystems, most importantly the LFortran compiler and its AST parser.
This requires fpm to handle C++ headers and modules (source scanner) and being able to link Fortran and C++ correctly into executables.

__Expected outcomes:__ fpm integrates with a C++ compiler and successfully builds a C++ package.

__Skills preferred:__ Fortran and C++ programming

__Difficulty:__ easy, 175 hours

__Mentors:__
Sebastian Ehlert ([@awvwgk](https://github.com/awvwgk)),
Ivan Pribec ([@ivan-pi](https://github.com/ivan-pi/))

## Tree shaking

Building a large dependency (such as stdlib, for example) is both slow and increases the size
of the produced object and executable binaries.
"Tree shaking" is an optimization technique commonly used in the JavaScript ecosystem.
It allows a build system to exclude unused modules and procedures from dependencies.
For example, if a small fpm project uses only `optval()` from `stdlib_optval`,
fpm should only need to build `stdlib_optval` and `stdlib_kinds` (dependency of `stdlib_optval`).
While initially perhaps negligible, this problem will become more apparent as the fpm
ecosystem grows and more large packages become fpm-compatible.

__Expected outcomes:__ fpm successfully builds subsections of package dependencies.

__Skills preferred:__ Fortran programming

__Difficulty:__ intermediate, 350 hours

__Mentors:__
Laurence Kedward ([@lkedward](https://github.com/LKedward)),
Sebastian Ehlert ([@awvwgk](https://github.com/awvwgk))

## Parallel builds
Currently, `fpm` builds Fortran packages serially: one file at a time.
Because `fpm` is written in Fortran, however, independent branches of the file dependency tree could be built parallel using Fortran's native parallel programming features, which are usually referred to as [Coarray Fortran](https://www.youtube.com/watch?v=01-ez4v4YPc).
The International Fortran Conference 2021 keynote address presented a [mock demonstration](https://www.youtube.com/watch?v=ZTidOSH3Ank&t=1460s) how the use of the Framework for Extensible Asynchronous Task Scheduling ([FEATS](https://github.com/sourceryinstitute/feats)) could be applied to parallelize the `fpm` build process based on traversing a dependency tree encapsulated in a Directed Acyclic Graph ([DAG](https://github.com/sourceryinstitute/dag)) bobject.

__Expected outcomes:__ `fpm` successfully executes packages build processes in parallel

__Skills preferred:__ Fortran programming and parallel programming

__Difficulty:__ advanced, 350 hours

__Mentors:__
Damian Rouson [@rouson](https://github.com/rouson)
Brad Richardson [@everythingfunctional](https://github.com/everythingfunctional)


# Fortran Standard Library ([stdlib](https://github.com/fortran-lang/stdlib))

## OS integration: File system

Currently, file system operations such as listing contents of directories, traversing directories, and similar,
are restricted to 3rd party libraries and compiler extensions that are platform-specific and not portable.
This project will entail designing and implementing a cross-platform solution for file system operations.

__Related issues:__
- [stdlib#201](https://github.com/fortran-lang/stdlib/issues/201): File system operations
- [stdlib#220](https://github.com/fortran-lang/stdlib/issues/220): API for file system operations, directory manipulation

__WIP implementation:__
- [stdlib_os](https://github.com/MarDiehl/stdlib_os)

__Expected outcomes:__ Implemented an stdlib module that provides cross-platform file-system utilities

__Skills preferred:__ Fortran and C programming, experience using Linux, macOS, and Windows

__Difficulty:__ intermediate, 350 hours

__Mentors__:
Arjen Markus ([@arjenmarkus](https://github.com/arjenmarkus)),
Milan Curcic ([@milancurcic](https://github.com/milancurcic))

## OS integration: Subprocesses

Cross-platform solution to abstract POSIX and Windows API for creating subprocesses.

__Related issues:__
- [stdlib#22](https://github.com/fortran-lang/stdlib/issues/22): Interface to POSIX I/O API
- [stdlib#308](https://github.com/fortran-lang/stdlib/issues/308): Subprocesses and Multiprocessing

__Discourse thread:__
- [Ideas for command module](https://fortran-lang.discourse.group/t/ideas-for-command-module/439)

*Difficulty*: intermediate, 350 hours

__Mentors:__ Sebastian Ehlert ([@awvwgk](https://github.com/awvwgk))

## Sparse matrices

Implementing a standardized API for procedures to handle (COO and CSR) sparse matrices.
Both non-OO low-level API and OO API should be implemented.

__Related issue__:
- [#38](https://github.com/fortran-lang/stdlib/issues/38)

__WIP implementation__:
- [#189](https://github.com/fortran-lang/stdlib/pull/189)

__Expected outcomes:__ Implemented sparse matrix functionality in the `stdlib_linalg` module

__Skills preferred:__ Fortran programming, understanding of linear algebra

__Difficulty:__ advanced, 350 hours

__Mentors:__
Ondřej Čertík ([@certik](https://github.com/certik)),
Ivan Pribec ([@ivan-pi](https://github.com/ivan-pi/)),
Jeremie Vandenplas ([@jvdp1](https://github.com/jvdp1))

# LFortran ([lfortran](https://gitlab.com/lfortran/lfortran))

## Compile stdlib, fpm, and other Fortran-lang projects

In this project, the student would work on implementing LFortran features
toward successfully compiling stdlib, fpm, and other Fortran-lang projects.

The project can be any one of the following,

1. Compile with `--symtab-only` mode (Recommended for 18 hours/week sized projects)
2. Compile with normal `lfortran` i.e., without using any extra flags - `stdlib` already compiles with `--symtab-only` mode (though `stdlib/tests` don't work as of now but other than that everything works). For compiling without any flags, the work is in progress. [This gist](https://gist.github.com/czgdp1807/a4ad276fdb42f6ebb043389427fba635) contains instructions to find out the current state. You can do something similar for `fpm` and other Fortran-lang projects. Note that, it would be good to use a specific commit of `stdlib`, `fpm` through out the project, instead of always using the `master`/`main` branches. (Recommended for 36 hours/week sized projects. For `stdlib` we will consider 18 hours/week sized projects because, `--symtab-only` mode is already working to a great extent).
3. Adding support to LLVM backend for `stdlib` - This cannot be done without significantly making progress on second idea (i.e., the above point). So, it is recommended for 36 hours/week sized projects.

__Expected outcomes:__ LFortran can build stdlib and fpm.

__Skills preferred:__ Fortran and C++ programming

__Difficulty:__ intermediate, 350 hours

**Mentors** - Gagandeep Singh (Gitlab - [@czgdp18071](https://gitlab.com/czgdp18071))

## Allow running Fortran in the browser

This project would entail working with LFortran, LLVM, Emscripten,
and Webassembly to allow running Fortran in the browser.

- use LLVM and Emscripten to compile Fortran code to Webassembly
- create custom Webassembly backend for LFortran and compile LFortran itself to Webassembly

Relevant issues:

* https://gitlab.com/lfortran/lfortran/-/issues/583
* https://gitlab.com/lfortran/lfortran/-/merge_requests/1549
* https://gitlab.com/lfortran/lfortran/-/merge_requests/1385

__Expected outcomes:__ LFortran can compile Fortran code, as well as bootstrap itself, to Weabassembly.

__Skills preferred:__ Fortran and C++ programming

__Difficulty:__ intermediate, 350 hours

**Mentors** - Ondřej Čertík

## Compiling SciPy with LFortran

Compile all Fortran files in SciPy with LFortran. This project involves making improvements to the fixed form parser in LFortran if needed and then mainly implementing the rest of the semantics that is needed to compile the Fortran files with LFortran.

Being able to compile SciPy with LFortran would make a huge impact on both LFortran and SciPy.

__Expected outcomes:__ LFortran can compile all Fortran code in SciPy.

__Skills preferred:__ Fortran and C++ programming

__Difficulty:__ intermediate, 350 hours

**Mentors** - Ondřej Čertík

## Parser + ASR (for F2PY)
Enhance the frontend parser to allow for more generic extensions and keywords. In particular, parsing the `pyf` or signature file format consumed by F2PY. This would mean that SciPy can be directly transformed to the ASR representation without a fixed form parser. 

This also involves adding nodes to the ASR itself.

*Difficulty*: intermediate, 350 hours

__Expected outcomes:__ LFortran's ASR is improved such that it can parse the `pyf` format consumed by F2PY.

__Skills preferred:__ Fortran and C++ programming

__Mentors:__ Rohit Goswami ([@HaoZeke](https://github.com/HaoZeke))

## Language Server

This project would be used to first serialize the ASR and then use it within a language server.

__Expected outcomes:__ LFortran can be used as a Fortran language server that can be used in other software such as source code editors and IDEs.

__Skills preferred:__ Fortran and C++ programming

__Difficulty:__ intermediate, 350 hours

__Mentors:__ Ondřej Čertík ([@certik](https://github.com/certik))

# Other

## Coarray Fortran Framework of Efficient Interfaces to Network Environments ([Caffeine](https://github.com/berkeleylab/caffeine))

This project would add support for grouping images (parallel processes) into teams that allow submodes to execute independently.
Caffeine 0.1.0 uses the [GASNet-EX](https://go.lbl.gov/gasnet) networking middleware software as a back end for supporting most of the non-coarray parallel features of Fortran 2018 except for the intrinsic derived `team_type` and related features.
Work is underway to support the coarray features that most applications will need for expressing custom parallel algorithms.
The teams feature set is the one significant non-coarray parallel group of features not yet implemented in Caffeine.

__Expected outcomes:__ Caffeine can be used to create images groups in execution parallel programs

__Skills preferred:__ Fortran and C programming

__Difficulty:__ intermediate, 175 hours

__Mentors:__ Damian Rouson ([@rouson](https://github.com/rouson))

## Port fortran-lang.org to Sphinx

This project would involve porting the Fortran-lang website from the current framework (Jekyll)
to Sphinx+Myst parser for internationalization support and ease of maintenance.

__Expected outcomes:__ fortran-lang.org website and its content is completely ported to Sphinx and provides internationalization support.

__Skills preferred:__ Experience using Sphinx or other docs generators, CSS

__Difficulty__: intermediate, 350 hours

__Mentors:__ Sebastian Ehlert ([@awvwgk](https://github.com/awvwgk))

## Build or embed online playground for fortran-lang.org

An online (in-browser) Fortran playground on the landing page of fortran-lang.org
would allow visitors to try out Fortran immediately, without having to install
the compiler locally.
There are different possible approaches:
* Send source code to a server that compiles and runs the code and returns the output
* Compile and run a subset of Fortran in the browser via Webassembly and Emscripten
* Embed a reduced version of an LFortran Jupyter notebook
* Embed an existing playground like Repl.it or Compiler Explorer

__Expected outcomes:__ fortran-lang.org landing page has a working interactive playground.

__Skills preferred:__ HTML, CSS, JavaScript

__Difficulty:__ intermediate, 175 hours

__Mentors:__ Milan Curcic ([@milancurcic](https://github.com/milancurcic))

## Get fortran-lang/minpack to be used in SciPy

[fortran-lang/minpack #14](https://github.com/fortran-lang/minpack/issues/14)

The participant would work with Fortran-lang and SciPy teams toward implementing
fortran-lang/minpack in SciPy.

__Expected outcomes:__ fortran-lang/minpack is incorporated into SciPy.

__Skills preferred:__ Fortran-C interop, Python

__Difficulty:__ easy, 175 hours

__Mentors:__ Sebastian Ehlert ([@awvwgk](https://github.com/awvwgk))