# Introduction 
Welcome to the Fortran-Lang ideas page for students applying for Google Summer of Code (GSoC).
If you are student interested in applying for GSoC, see the
[Student instructions](https://github.com/fortran-lang/fortran-lang.org/wiki/GSoC-2021-Student-instructions)
page for more information on how to apply.

The list here is based on priorities identified by Fortran-Lang contributors and should inform students
as to the state and direction of each project. If you are interested in an idea on this page, please
contact us on our [Discourse](https://fortran-lang.discourse.group/c/gsoc-2021/11)
to ask any questions and get the latest information about the project idea.
Please read the existing discussion(s) in any linked issues.

The project ideas on this page are grouped by parent repository.
Please familiarize yourself with each repository before exploring the ideas here.

Contacts for mentors: https://github.com/fortran-lang/fortran-lang.org/wiki/GSoC-2021-Mentors

# Contents

- [Fortran Package Manager (fpm)](#fortran-package-manager-fpm)
  - [Local package registry](#local-package-registry)
  - [Version constraint resolution](#version-constraint-resolution)
  - [Preprocessor support](#preprocessor-support)
  - [Handling compiler arguments](#handling-compiler-arguments)
  - [Extended Testing Support](#extended-testing-support)
  - [Source Code Distribution with Foreign Build Systems](#source-code-distribution-with-foreign-build-systems)
  - [Standard Conformance Suite](#standard-conformance-suite)
- [Fortran Standard Library (stdlib)](#fortran-standard-library-stdlib)
  - [Strings](#strings)
  - [Containers](#containers)
  - [OS Integration: File system](#os-integration-file-system)
  - [OS Integration: Subprocesses](#os-integration-subprocesses)
- [LFortran](#lfortran)
  - [Finish AST generation](#finish-ast-generation)
  - [Implementation of features on the ASR and LLVM level](#implementation-of-features-on-the-asr-and-llvm-level)
  - [Improve x86 code generation](#improve-x86-code-generation)
  - [Automatic Fortran to Python wrapping](#automatic-fortran-to-python-wrapping)
  - [Finish the automatic formatter (lfortran fmt)](#finish-the-automatic-formatter-lfortran-fmt)
  - [Allow to use gfortran compiled module files](#allow-to-use-gfortran-compiled-module-files)
- [Parsing and Tokenization](#parsing-and-tokenization)
  - [Roundtrip Parser](#roundtrip-parser)
- [Documentation tools](#documentation-tools)
  - [Maintenance of the FORD project](#maintenance-of-the-ford-project)
  - [Use fpm package manifest as project file](#use-fpm-package-manifest-as-project-file)
- [Submitting your own idea](#submitting-your-own-idea)


# Fortran Package Manager ([fpm](https://github.com/fortran-lang/fpm))

## Local package registry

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
- [fpm-search](https://github.com/brocolis/fpm-search): fpm app for searching the registry for fpm packages

__Mentors:__
Laurence Kedward ([@lkedward](https://github.com/lkedward)),
Milan Curcic ([@milancurcic](https://github.com/milancurcic))

## Version constraint resolution

The current decentralized package system in fpm allows dependencies to be fetched via a git repository URL. As part of this, a git tag or commit can be given to require a specific version of a dependency. There is however no way of specifying version compatibility requirements (_e.g._ `>= 1.0.0, <2.0.0`) and no way to resolve such requirements across a dependency tree.

This project will involve:

- Defining a manifest syntax for version compatibility matching
- Implementing support in fpm for solving a set of version compatibility constraints

A possible approach would be to to interface with an existing satisfiability solver such as:

- [libsolv](https://github.com/openSUSE/libsolv):
  interface via `iso_c_binding` as a separate fpm package

__See also:__ existing options for version matching syntax:

- [conda](https://docs.conda.io/projects/conda-build/en/latest/resources/package-spec.html#package-match-specifications)
- [npm](https://docs.npmjs.com/about-semantic-versioning/)
- [cargo](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html)

__Mentors:__
Brad Richardson ([@everythingfunctional](https://github.com/everythingfunctional)),
Sebastian Ehlert ([@awvwgk](https://github.com/awvwgk))

## Handling compiler arguments

Fpm currently has limited support for specifying the command line arguments supplied to the compiler and linker.
This is an important functionality when compiling Fortran and C code and is a high-priority item for fpm.
Once implemented this functionality also paves the way for supporting features such as OpenMP and MPI.

Compiler argument handling must account for:

- Different compilers (_e.g._ `gfortran`, `ifort`)
- Different build profiles (_e.g._ `release`, `debug`, `custom`)
- Different argument types (_e.g._ link-time, local-project, project-wide, ...)

This project will involve:

- Implementing manifest syntax for abstracting common compiler options (_e.g._ `fast-math`)
- Implementing manifest syntax for manually specifying compiler flags for different build profiles / different compilers
- Implementing logic for how compiler arguments propagate between dependencies

__Related issues:__
- [fpm#112](https://github.com/fortran-lang/fpm/issues/112): Thread about managing flags
- [fpm#223](https://github.com/fortran-lang/fpm/issues/223): Compiler support and recognizion
- [fpm#350](https://github.com/fortran-lang/fpm/issues/350): Proposal for manifest syntax

__Mentors:__
Laurence Kedward ([@lkedward](https://github.com/lkedward)),
Ondrej Certik ([@certik](https://github.com/certik)),
Brad Richardson ([@everythingfunctional](https://github.com/everythingfunctional))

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

__Mentors:__ 
Laurence Kedward ([@lkedward](https://github.com/lkedward)),
Milan Curcic ([@milancurcic](https://github.com/milancurcic))

## Extended Testing Support

The aim of this project is it to create a manifest specification to provide defaults to executable targets in fpm projects.
Information can be passed as environment variables, command line arguments or as runner.
Desired features include:

- Programs should have a way to find resources of which the relative position within the project source directory is known.
- The current binary directory to access other targets within a project.
- Default runners like `mpirun`/`cafrun` or scripts from test frameworks should be usable to launch programs.
- A general syntax to define environment variables and command line arguments should be defined.

Some features should be implemented directly in fpm, while more elaborated functionality could be implemented in a separate fpm package as and official Fortran-lang fpm package.

__Related issues:__
- [fpm#179](https://github.com/fortran-lang/fpm/issues/179): Testing with fpm test

__Related discussions:__
- [fpm#328](https://github.com/fortran-lang/fpm/discussions/328): Example which requires external data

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

__Mentors:__
Damian Rouson ([@rouson](https://github.com/rouson)),
Arjen Markus ([@arjenmarkus](https://github.com/arjenmarkus)),
Ondřej Čertík ([@certik](https://github.com/certik))

# Fortran Standard Library ([stdlib](https://github.com/fortran-lang/stdlib))

## Strings

Traditionally, Fortran has had limited capabilities for strings and working with text data in general.
Things have somewhat improved with Fortran 2003 that introduced deferred-length strings,
however the core language still doesn't permit arrays of variable-length strings.
Further, functions for splitting, joining, and sorting strings that are common in many other languages
are not available in Fortran out of the box.
This project will entail designing, implementing, and testing a suite of string functions and data types in the Fortran stdlib.

__Related issues:__
- [stdlib#69](https://github.com/fortran-lang/stdlib/issues/69): String handling routines
- [stdlib#241](https://github.com/fortran-lang/stdlib/issues/241): Include a `split` function (202X feature)
- [stdlib#268](https://github.com/fortran-lang/stdlib/issues/268): Proposal for lists of strings

__Prior work:__
- `iso_varying_string` (functional string handling)
  - implementation by [Rich Townsend](http://www.astro.wisc.edu/~townsend/static.php?ref=iso-varying-string)
  - implementation by [Brad Richardson](https://gitlab.com/everythingfunctional/iso_varying_string)
  - implementation by [J.L. Schonfelder](https://cyber.dabamos.de/programming/modernfortran/iso_vsta.f95)
- [ftlString](https://github.com/SCM-NV/ftl/blob/master/src/ftlString.F90) with Python string like API
- [StringiFor](https://github.com/szaghi/StringiFor) object-oriented string manipulation
- [M_strings](https://github.com/urbanjost/M_strings) procedural / functional string manipulation
- and more, see [stdlib#69](https://github.com/fortran-lang/stdlib/issues/69)

__WIP:__
- [stdlib#269, stdlib#311](https://github.com/fortran-lang/stdlib/pull/311): String list
- [fortran202x_split](https://github.com/milancurcic/fortran202x_split): Implementation of the Fortran 202x `split` intrinsic

__Mentors:__ 
Brad Richardson ([@everythingfunctional](https://github.com/everythingfunctional)),
Milan Curcic ([@milancurcic](https://github.com/milancurcic))

## Containers

Fortran offers all the ingredients needed for building a library of abstract data types, such as linked lists, heaps or binary trees. There is quite a lot of material available already, but the aim of this project is to provide a standardized implementation that can be used "off the shelf". Requirements include storage of arbitrary types of data and flexible API, so that all common uses are covered, open to further expansion.

Implementing a whole library would be ambitious, and given the historical focus of Fortran on performance, it may be more appropriate to restrict this project to one particular type, for instance a linked list, and examine a number of implementations and their performance characteristics. This would include timing under various usage scenarios, memory use (amount and fragmentation), and other aspects.

__Related issues:__
- [stdlib#27](https://github.com/fortran-lang/stdlib/issues/27): Define a base user class to support ADTs, sorting
- [stdlib#68](https://github.com/fortran-lang/stdlib/issues/68): Linked list

__Mentors:__
Arjen Markus ([@arjenmarkus](https://github.com/arjenmarkus)),
Milan Curcic ([@milancurcic](https://github.com/milancurcic))

## OS integration: File system

Currently, file system operations such as listing contents of directories, traversing directories, and similar,
are restricted to 3rd party libraries and compiler extensions that are platform-specific and not portable.
This project will entail designing and implementing a cross-platform solution for file system operations.

__Related issues:__
- [stdlib#201](https://github.com/fortran-lang/stdlib/issues/201): File system operations
- [stdlib#220](https://github.com/fortran-lang/stdlib/issues/220): API for file system operations, directory manipulation

__WIP implementation:__
- [stdlib_os](https://github.com/MarDiehl/stdlib_os)

__Mentors__:
Arjen Markus ([@arjenmarkus](https://github.com/arjenmarkus)),
Marshall Ward ([@marshallward](https://github.com/marshallward))

## OS integration: Subprocesses

Cross-platform solution to abstract POSIX and Windows API for creating subprocesses.

__Related issues:__
- [stdlib#22](https://github.com/fortran-lang/stdlib/issues/22): Interface to POSIX I/O API
- [stdlib#308](https://github.com/fortran-lang/stdlib/issues/308): Subprocesses and Multiprocessing

__Discourse thread:__
- [Ideas for command module](https://fortran-lang.discourse.group/t/ideas-for-command-module/439)

__Mentors:__
Sebastian Ehlert ([@awvwgk](https://github.com/awvwgk)),
Milan Curcic ([@milancurcic](https://github.com/milancurcic))
Marshall Ward ([@marshallward](https://github.com/marshallward))

# LFortran

Here we list some of the main projects, see https://gitlab.com/lfortran/lfortran/-/wikis/GSoC-2021-Ideas for more ideas.

Feel free to propose any project idea that you like to improve [LFortran](https://lfortran.org/), for example by browsing open issues:

https://gitlab.com/lfortran/lfortran/-/issues

We list the project ideas sorted by priority that we would like to see them implemented.

## Finish AST generation

LFortran has a Bison based parser implemented in the [parser.yy](https://gitlab.com/lfortran/lfortran/-/blob/0391231553932e7df230c7c88bc05528d5348f85/src/lfortran/parser/parser.yy) file that can parse most of Fortran. Not all the grammar rules there are converted to AST yet. The purpose of this project would be to systematically go over the `parser.yy` file and ensure AST is always generated for all grammar rules. [AST.asdl](https://gitlab.com/lfortran/lfortran/-/blob/0391231553932e7df230c7c88bc05528d5348f85/grammar/AST.asdl) contains a list of AST nodes. You can read the comment there that explains the background and design motivation behind AST. The AST nodes are constructed from the grammar actions (specified between the `{ ... }` in `parser.yy`) using macros that are defined in the [semantics.h](https://gitlab.com/lfortran/lfortran/-/blob/0391231553932e7df230c7c88bc05528d5348f85/src/lfortran/parser/semantics.h) file.

The project would add all missing AST nodes into `AST.asdl`, add macros to `semantics.h` and use them in `parser.yy`.

If you have any questions, please do not hesitate to ask, we can discuss or provide more details.

__Mentors:__
Ondrej Certik ([@certik](https://github.com/certik))

## Implementation of features on the ASR and LLVM level

The roadmap https://gitlab.com/lfortran/lfortran/-/issues/272 issue contains a list of Fortran features that we want implemented. Each feature should be implemented at the ASR level and in the LLVM backend to be complete. If AST is missing for a given feature, then it has to be implemented also.

Here you can pick a feature or a set of features from the list and propose it as a GSoC project. In other words, this project idea can accommodate multiple student projects.

List of resources for more information and background:

* [ASR.asdl](https://gitlab.com/lfortran/lfortran/-/blob/0391231553932e7df230c7c88bc05528d5348f85/grammar/ASR.asdl), the comment at the top explains the design motivation
* [asr_to_llvm.cpp](https://gitlab.com/lfortran/lfortran/-/blob/0391231553932e7df230c7c88bc05528d5348f85/src/lfortran/codegen/asr_to_llvm.cpp) is the LLVM backend
* [ast_to_asr.cpp](https://gitlab.com/lfortran/lfortran/-/blob/0391231553932e7df230c7c88bc05528d5348f85/src/lfortran/semantics/ast_to_asr.cpp) is the AST -> ASR conversion where all semantics checks are being done and compiler errors reported to the user
* [Developer Tutorial](https://docs.lfortran.org/developer_tutorial)

If you have any questions, please do not hesitate to ask, we can discuss or provide more details.

__Mentors:__
Ondrej Certik ([@certik](https://github.com/certik))

## Improve x86 code generation

LFortran has a very fast x86 code generation backend implemented in [asr_to_x86.cpp](https://gitlab.com/lfortran/lfortran/-/blob/e53817bf2c44eccf83aa50f12c395954089f895c/src/lfortran/codegen/asr_to_x86.cpp) which allows very fast compiling (many times faster than going via LLVM). The x86 backend does not do any optimizations, so it is meant to be used in Debug mode only. As every backend in LFortran, the backend receives the code as [ASR](https://gitlab.com/lfortran/lfortran/-/blob/0391231553932e7df230c7c88bc05528d5348f85/grammar/ASR.asdl), and it recursively walks over each ASR node and generates x86 machine code.

The purpose of this project would be to extend this backend to cover more Fortran features.

If you have any questions, please do not hesitate to ask, we can discuss or provide more details.

__Mentors:__
Ondrej Certik ([@certik](https://github.com/certik))


## Automatic Fortran to Python wrapping

Add a backend to LFortran that automatically exposes (eventually all) Fortran module contents to Python. Similar to how f2py works, but using a robust production level parser and semantic analysis from LFortran.

__Related issues:__
- [lfortran#133](https://gitlab.com/lfortran/lfortran/-/issues/133): Automatic wrappers Fortran -> Python

__Mentors:__
Ondrej Certik ([@certik](https://github.com/certik)),

## Finish the automatic formatter (lfortran fmt)

Here is a list of issues that should be fixed in order to make automatic formatting via `lfortran fmt` more useful: https://gitlab.com/lfortran/lfortran/-/milestones/2. This project could work on fixing those and implement other improvements in order for `lfortran fmt` to work on some projects such as `stdlib`.


__Mentors:__
Ondrej Certik ([@certik](https://github.com/certik))

## Allow to use gfortran compiled module files

There is a prototype parser for gfortran module files here: https://gitlab.com/lfortran/lfortran.py/-/blob/7a3b356122174d291562a5c47f0d2c9dc3b183da/lfortran/adapters/gfortran/mod.py. Port it to C++ and the current LFortran, and then allow such modules to be "used" in LFortran.

__Related issues:__
- [lfortran#52](https://gitlab.com/lfortran/lfortran/-/issues/52): Allow to "use" modules compiled by gfortran

__Mentors:__
Ondrej Certik ([@certik](https://github.com/certik)),


# Parsing and Tokenization

## Roundtrip Parser

Modify one of the following Fortran parsers as a roundtrip parser, which can recreate the original source code by fully capturing formatting data (case-sensitive variable names, whitespace, comments, etc.) alongside the syntactically essential content. The goal would be to develop code that both LFortran and Flint could use.

- [LFortran](https://lfortran.org/)
- [Flint](https://github.com/marshallward/flint/)

__Mentors:__
Ondrej Certik ([@certik](https://github.com/certik)),
Marshall Ward ([@marshallward](https://github.com/marshallward))

# Documentation tools

## Maintenance of the [FORD](https://github.com/Fortran-FOSS-Programmers/ford) project

- Check and organize the issue tracker
- Sort and review pull request
- Ping pull request authors and merge patches

__Mentors:__
Brad Richardson ([@everythingfunctional](https://github.com/everythingfunctional)),
Sebastian Ehlert ([@awvwgk](https://github.com/awvwgk))

## Use fpm package manifest as [FORD](https://github.com/Fortran-FOSS-Programmers/ford) project file

- extract meta data from fpm.toml file instead of FORD project file

__Mentors:__
Sebastian Ehlert ([@awvwgk](https://github.com/awvwgk)),
Brad Richardson ([@everythingfunctional](https://github.com/everythingfunctional))

# Submitting your own idea

You are welcome to apply with your own idea if there is something not on this page that you are interested in and that you think would be a good addition to one of the repositories listed here.

As with the ideas listed here, please discuss your novel idea with us on our [Discourse](https://fortran-lang.discourse.group/c/gsoc-2021/11) before making your application. 
This allows us to give feedback on the suitability of your idea as a Fortran-Lang GSoC project and identify potential mentors.
