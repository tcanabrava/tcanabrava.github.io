+++
title = "Building KDE Frameworks Tier 1 with easypp"
date = 2026-12-12
description = "How easypp built all 29 KDE Frameworks Tier 1 libraries on Linux without a project file while keeping the CMake builds working."
slug = "easypp-kde-frameworks-tier-1"

[taxonomies]
tags = ["cpp", "kde", "qt", "tooling"]
categories = ["easypp"]
+++

I started easypp to make everyday C++ work simpler. For a small project, I
can put the sources in the usual directories and type `easypp build`. The
tool works out which files belong to each library or program. How far
could that go with a codebase people already use?

I tried it on KDE Frameworks. On Linux, easypp built the libraries from
all 29 Tier 1 repositories without a single easypp project file. The same
adapted source trees still build with CMake.
[KDE Frameworks API reference](https://api.kde.org/index.html)

I built and installed the original revisions with CMake first, then used
those builds as a reference. For some frameworks I verified the core
library. For others I also checked tests, command-line tools, QML plugins
or installed files.

<!-- more -->

## Giving each library a directory

CMake already knows which target owns a file because it has
`target_sources()` and `add_library()`. easypp gets that information from the
source tree. A directory under `src/libs/` is a library, and an include such
as `<mylib/header.h>` tells easypp which local library a program uses.

KItemModels is a good example. I moved the model classes into
`src/libs/KF6ItemModels/` and the C++ QML plugin into
`src/libs/itemmodelsplugin/`. The plugin's `qml/qmldir` declares
`org.kde.kitemmodels`. The existing `src/CMakeLists.txt` could point to both
new directories and keep its existing build directories, targets and QML
install rules.

```cmake
add_subdirectory(libs/KF6ItemModels core)
if (TARGET Qt6::Qml)
    add_subdirectory(libs/itemmodelsplugin qml)
endif()
```

KQuickCharts gave me a case where moving files was only half the work.
I put the vertex and fragment shaders alongside the QuickCharts module
that uses them, under `src/libs/QuickCharts/shaders/`. easypp learned to run
Qt's `qsb` tool on those files and bundle the compiled shaders where the
QML module expects them. I checked the rendering against the CMake build
as well as running the tests.

In KUserFeedback, I moved the survey expression grammar next to the library
that uses it and gave the C++ scanner and parser the extensions `.lpp` and
`.ypp`. easypp can infer Flex and Bison from those files. The existing CMake
build still generates the parser from the same grammar. The change is useful
to any project with an expression parser, which is exactly the kind of
lesson I wanted from trying somebody else's code.

## When the project needs its own generator

The first time my easypp build of KSyntaxHighlighting printed its list of
languages, it looked fine. Then I compared it with the list from CMake and
found 49 missing syntax definitions. The library compiled, the command-line
highlighter ran, and it was easy to miss how much of the library's data
was absent.

KSyntaxHighlighting has Perl and Python generators that derive syntax
definitions from other definitions. It also builds and runs a host tool,
`katehighlightingindexer`, which compacts the XML and builds the syntax
index. Those are steps specific to the project. Qt's `rcc` can take it from
there once it has the resource manifest.

The port uses an optional `easypp/generate.py`. easypp calls it with `plan`
to ask for the jobs and their inputs and outputs. When a job needs to run,
easypp calls it with `generate`, the job name and a directory under the build
profile. The script runs the existing generators and builds the host tool
with easypp. easypp uses the declared dependencies to schedule the jobs and
feeds the generated `.qrc` through its normal Qt resource build. A second
build skipped generation. Deleting a declared output causes its job to run
again.

That recovered all 49 missing definitions. The compiled index and the
compressed XML matched the CMake outputs byte for byte. All nine upstream
tests passed against the easypp-built shared library, and I also exercised
the QML plugin and the command-line highlighter. The relocated source tree
still built with CMake and installed the same set of files.

## Trying it alongside CMake

To try easypp while keeping CMake, give each library, program and test its
own place under `src/libs/`, `src/bin/` or `src/tests/`, and point the existing
CMake targets at those same files. Reach for `easypp/generate.py` when a
project-specific step needs to produce a file for the build (unless easypp can handle those automatically, which is the case for all qt generators, flex, bison, wayland-protocols, soap, and a few more - see the documentation)

[easypp project page](@/projects/easypp/index.md) · [easypp on GitHub](https://github.com/tcanabrava/easypp)
