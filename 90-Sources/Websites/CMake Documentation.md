---
aliases:
  - CMake Reference Documentation
  - cmake(1)
tags:
  - type/source
  - domain/computer-science
  - level/L2
kind: website
tier: A
authors:
  - Kitware and CMake contributors
institution: Kitware
year: 2024
url: "https://cmake.org/cmake/help/latest/"
access: free
---

# CMake Documentation

> [!abstract]
> The official reference of CMake, the cross-platform build-system generator: the `cmake(1)` command line (configure, build, install), the CMake language and its commands, and the variables that control compilation and installation.

## Why this source

Many C and C++ tools used in bioinformatics are built with CMake, and building them on a cluster without root access means configuring a build directory, choosing an install prefix and getting shared libraries found at run time. The documentation is versioned per CMake release, which matters because defaults change between versions.

## Coverage

| Part | Content | Vault notes |
|---|---|---|
| `cmake(1)` | Generating a project buildsystem from a source tree into a build tree (`cmake -S <source> -B <build>`, the build directory is created if missing), `-D` cache entries such as `CMAKE_BUILD_TYPE`, `cmake --build <dir>` (with a parallel level), `cmake --install <dir>` | [[Compilation and Linking]] |

Cited in [[Compilation and Linking]].

## How to use it

- L2: read the `cmake(1)` manual's sections on generating a buildsystem, building and installing, then build one small tool out of source with an install prefix in your home directory.
- Use the page for the CMake version you run (`cmake --version`); the documentation has one tree per release.

## Caveats

- Verified in this pass (web search): the `cmake(1)` manual and its `-S`/`-B`, `--build` and `--install` signatures, and the use of `CMAKE_BUILD_TYPE` as a cache variable. The behavior of install-time run paths (`CMAKE_INSTALL_RPATH`) was not found in the search results; the vault shows it as an observed run of CMake 3.28, not as a documented rule.
- Reference style, not a tutorial; the official tutorial is a separate section of the same site.
