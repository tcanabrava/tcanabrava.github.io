+++
title = "easypp"
description = "A convention-based build tool for small C and C++ projects."
weight = 40
+++

Put an executable in `src/bin` and a library in `src/libs`. easypp uses
the directory layout to find targets and reads the source to work out which
libraries each program needs. Use `easypp run` to build and run a program,
`easypp test` to run the tests, or `easypp export-cmake` to generate a
CMake project.

The repository includes examples for Qt, C++ modules and a Mandelbrot renderer
that combines MPI, OpenMP and CUDA on Slurm. [easypp on GitHub](https://github.com/tcanabrava/easypp)
