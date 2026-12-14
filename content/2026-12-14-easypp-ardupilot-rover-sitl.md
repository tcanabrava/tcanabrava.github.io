+++
title = "Building ArduPilot’s Rover SITL with easypp"
date = 2026-12-14
description = "Compiling Ardupilot with Easypp"
slug = "easypp-ardupilot-rover-sitl"

[taxonomies]
tags = ["cpp", "ardupilot", "tooling"]
categories = ["easypp"]
+++

## From KDE Frameworks to Rover

In my previous post, I built the libraries from [all 29 KDE Frameworks Tier 1 repositories](@/2026-12-12-easypp-kde-frameworks-tier-1.md)
on Linux with easypp. I kept their CMake builds working. Much of that work
was giving libraries, QML plugins, and tools a place in the source tree
where easypp could find them. A few projects also taught easypp about
inputs like Qt shaders and C++ grammars.

I wanted to know what would happen with a different sort of C and C++
project. I picked ArduPilot’s Rover in software-in-the-loop (SITL) mode, 
`waf` project manager and more than 1.300 files of C and C++.

It brings its own board settings, vendor code, and generated inputs.

## Ardupilot

I ran `build/release/bin/ardurover --help` in my ArduPilot checkout after
building Rover SITL with easypp. The build compiled 1,377 C and C++
translation units, including 177 generated ones, and linked LittleFS and
Picolibc as separate libraries. The root `easypp.conf` was 12 lines.

What I liked was being able to see the pieces of the build in the source
tree. Rover had a directory of its own. Each vendor library kept its
compiler flags beside its sources. Easypp could use those boundaries to
work out what to compile and link.

<!-- more -->

## Putting build decisions in the source tree
The `git diff` of the changes needed to compile ardupilot were honestly quite trivial: I just had to `move` files around. a lot of files.

I used the original working Rover build as a reference and moved source
selection into the layout. Example and test sources, other vehicles, and
code for other boards could each have a place of their own.

Rover went under `src/bin/ardurover/`. The other vehicles and sources for
other targets got their own directories outside the default build. The
Picolibc and LittleFS flags moved into `easypp.conf` files in their own
library directories. Here is the whole LittleFS file:

```toml
[[compile]]
path = "**"
flags = ["-DLFS_NO_DEBUG", "-DLFS_NO_WARN", "-DLFS_NO_ERROR", "-DLFS_NO_ASSERT"]
```

The pattern is relative to that library. Its flags go to its own sources,
and easypp uses the same rules in the compile database and CMake export.
Picolibc has a longer list, including symbol renames for its number parsers.
That list makes more sense next to Picolibc.

ArduPilot’s shared compatibility headers now have their own header-only
component. Rover and the vendor libraries can share those headers using
their existing include paths.

The root config holds two lwIP exclusions and
two rules for sources that need different floating-point flags.
the `compile_commands.json` made by easypp matches the reference build and found the same set of
Rover sources and the same scoped flags.
[Easypp build guide](https://github.com/tcanabrava/easypp/blob/main/docs/build.md)

## Which choices belong in a build?

I prefer to ship a single feature set when I can. Users get a consistent
program, and maintainers have one combination of dependencies to test.
Easypp can use the project’s includes to find the libraries that feature
set needs.

A board, a compiler, or a sysroot is a choice I do want to see. Easypp
loads `.env` from the project, and `--env <file>` lets me name the
environment for a particular build. Values from that file take precedence
over `.env`, which takes precedence over my shell. I can see the compiler
and flags for a build without first tracing a series of feature checks.

In this port, `./configure` writes `.env` for Rover SITL. The board and
version headers, ROMFS, MAVLink and DroneCAN bindings, Lua bindings, and
the Picolibc header are generated separately under `build/easypp/sitl/`.
With those files in place, the build I ran was:

```sh
./configure
easypp build --release --jobs 6 --no-provision
./build/release/bin/ardurover --help
```

ArduPilot’s generators supply the project-specific inputs. Easypp
compiles the generated sources with the rest of the project and tracks
the generated headers alongside its other dependencies.

## Where that leaves easypp

I started easypp for small C and C++ projects. I still want a program in
`src/bin/` to build without a project file. I’m happy to have an optional
one when there is a specific decision to record, like the version of a
library I’m installing or flags that belong to one set of sources. The
version goes into the installed pkg-config and CMake package files, so
people can use the library from their own build tools.

Between KDE Frameworks and Rover SITL, I’ve now used that approach on two
codebases with very different requirements. All 204 Easypp tests passed on
Linux, including the 13 opt-in tests. This is the point where I feel
comfortable asking people to try easypp on the projects they already
maintain. That’s what I wanted from 0.1.

[easypp project page](@/projects/easypp/index.md) · [easypp on GitHub](https://github.com/tcanabrava/easypp)
