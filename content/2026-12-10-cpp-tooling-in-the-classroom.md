+++
title = "What if C++ had a simpler frontend for everyday work?"
date = 2026-12-10
description = "Could tools like easypp give developers a common way to build, run and check a C++ project?"

[taxonomies]
tags = ["cpp", "tooling", "education", "kde"]
categories = ["easypp"]
+++

I was talking with someone from WG21 about tooling for C++. We talked about
formal verification, better warnings, and ways to help people understand what
their code is doing. Their answer, more or less, was this.

> We already have those tools.

I kept thinking about who gets to use them. A company can have excellent
checks wired into its build, with a team that knows how to keep them running.
A professor preparing an exercise and a student trying it at home may have
access to the same compiler and still have to piece together the rest.

<!-- more -->

## What if easypp were the frontend?

What if we could use a tool like easypp as the frontend for invoking the
compiler and the tools around it? Put a program in `src/bin`, type
`easypp run`, and the tool works out what to compile and link. Add a test
and `easypp test` picks it up. The compiler stays underneath, and the
command you start with describes what you're trying to do.
[easypp project page](@/projects/easypp/index.md)

The interesting part is what else that frontend could do once it knows how
the project builds. Take a student debugging a lifetime problem. Could the
same tool that builds their program also run an analyser with the same
include paths, defines and language mode? Could the professor ask them to
run one command and then reproduce the diagnostic on a different machine?
The compiler, editor and analyser could all start from the same description
of the project.

## Where WG21 fits into the conversation

That leaves a question I'd enjoy discussing with people in WG21 and with
the folks who build C++ tools. How much could we agree on about what a tool
needs to know to build or check a project? If that information could travel
between tools, a professor could include a check in an exercise and give
students a way to run it on their own machines.

That's the opportunity I kept coming back to after the conversation.
“We already have those tools” would land differently if a student could
open a project and use them before the end of the first lab.
