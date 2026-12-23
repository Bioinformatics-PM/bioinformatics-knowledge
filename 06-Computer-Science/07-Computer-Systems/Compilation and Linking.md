---
aliases:
  - Compiler
  - Linker
  - Static Library
  - Shared Library
  - Dynamic Linking
  - Dynamic Loader
  - Build System
  - Make
  - Makefile
  - CMake
  - RPATH
  - LD_LIBRARY_PATH
  - Compilation et édition de liens
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Unix Shell]]"
  - "[[File System]]"
  - "[[Shell Script]]"
  - "[[Process (Computing)]]"
related:
  - "[[Container]]"
  - "[[Dependency Management]]"
  - "[[Python Packaging]]"
  - "[[Virtual Memory]]"
  - "[[High-Performance Computing]]"
  - "[[Workflow Management System]]"
  - "[[Reproducibility]]"
  - "[[Parallel Computing]]"
projects: []
sources:
  - "[[Computer Systems - A Programmer's Perspective (Bryant)]]"
  - "[[Linux man-pages]]"
  - "[[MIT - The Missing Semester of Your CS Education]]"
  - "[[CMake Documentation]]"
  - "[[HPC Carpentry - Introduction to High-Performance Computing]]"
  - "[[Python Documentation]]"
---

# Compilation and Linking

> [!abstract]
> C and C++ tools arrive as source code: the compiler turns each source file into an object file, the linker joins objects and libraries into an executable, and at run time the dynamic loader must find every shared library again; most "it builds but does not run" errors belong to that last step.

## Definition

A C program becomes an executable in four stages run by the compiler driver (`gcc`): the **preprocessor** expands `#include` and macros, the **compiler** translates C into assembly, the **assembler** produces a relocatable **object file**, and the **linker** combines object files and libraries into an executable. Linking performs **symbol resolution** (each reference to a function or global variable is bound to exactly one definition) and **relocation** (code and data receive their final addresses).[^csapp7] A **static library** is an archive of object files whose needed members are copied into the executable at link time; a **shared library** is loaded at run time by the **dynamic linker** (`ld.so`), and one copy of its code in memory serves every process that uses it.[^csapp7][^ldso] A **build system** automates these commands: `make` reads a Makefile of targets, their dependencies and the commands that build them, and rebuilds only what is out of date;[^ms20meta] CMake generates such a build system from a project description and drives the build and the installation.[^cmake]

## Why it matters

- **Tools come as source.** Many aligners, assemblers and format libraries are written in C or C++; on a cluster without administrator rights, you build them into your home or project directory with an install prefix, after loading the compiler and libraries as environment modules.[^hpc]
- **Four distinct failures.** "undefined reference" (link time), "error while loading shared libraries: ... cannot open shared object file" (start-up), "symbol lookup error" (the wrong library was found) and a C library too old for the binary: each points to a different stage, and each is shown below.
- **Python sits on shared libraries.** NumPy's compiled core and every C extension module are shared libraries that the interpreter loads; `ctypes` calls any of them directly.[^pyctypes]
- **Reproducibility and portability.** The compiler version, its flags and the library versions are part of a result's provenance; when building is fragile, a [[Container]] or a package manager ([[Dependency Management]]) ships the built tool instead.

## Core (L2)

### From source files to a running process

```mermaid
flowchart LR
    M["main.c"] -->|"preprocess, compile, assemble<br/>gcc -c"| MO["main.o"]
    G["gc.c"] -->|"gcc -c -fPIC"| GO["gc.o"]
    GO -->|"gcc -shared"| SO["libseqgc.so.1"]
    MO -->|"link: ld via gcc"| EX["gccount<br/>(NEEDED: libseqgc.so.1, libc.so.6)"]
    SO -.->|"-lseqgc at link time"| EX
    EX -->|"run: ld.so finds and maps<br/>each NEEDED library"| P["process"]
```

The examples use a toy tool, `gccount`, which prints the GC fraction of each sequence given as an argument: `src/gc.h` declares `double gc_fraction(const char *seq, size_t n);`, `src/gc.c` defines it, and `src/main.c` calls it (GCC 13.3, GNU ld, Ubuntu 24.04, glibc 2.39).

### Compiling and linking by hand

```console
$ gcc -E src/main.c | wc -l
1168
$ gcc -c -O2 -Wall src/main.c -o main.o
$ gcc -c -O2 -Wall -fPIC src/gc.c -o gc.o
$ nm main.o
0000000000000000 r .LC0
                 U __printf_chk
                 U gc_fraction
0000000000000000 T main
                 U strlen
$ nm gc.o
0000000000000000 T gc_fraction
$ gcc main.o -o gccount
/usr/bin/ld: main.o: in function `main':
main.c:(.text.startup+0x46): undefined reference to `gc_fraction'
collect2: error: ld returned 1 exit status
$ gcc main.o gc.o -o gccount && ./gccount ACGT GGGCCA
ACGT	0.500
GGGCCA	0.833
$ ar rcs libgc.a gc.o
$ gcc -L. -lgc main.o -o gccount_static
/usr/bin/ld: main.o: in function `main':
main.c:(.text.startup+0x46): undefined reference to `gc_fraction'
collect2: error: ld returned 1 exit status
$ gcc main.o -L. -lgc -o gccount_static && ./gccount_static ATAT
ATAT	0.000
```

Preprocessing turned 8 lines into 1,168 (the expanded headers). `nm` lists symbols: `T` is defined in the object's code, `U` is used but undefined, to be resolved by the linker. Linking `main.o` alone fails because nothing defines `gc_fraction`. With the static archive, **order matters**: the linker scans its inputs left to right and takes from an archive only the members that resolve references still undefined at that point, so a library must come after the objects that use it.[^csapp7]

### Shared libraries and the dynamic loader

```console
$ gcc -shared -Wl,-soname,libseqgc.so.1 -o lib/libseqgc.so.1.0 gc.o
$ ln -sf libseqgc.so.1.0 lib/libseqgc.so.1 && ln -sf libseqgc.so.1 lib/libseqgc.so
$ gcc main.o -Llib -lseqgc -o bin/gccount
$ ./bin/gccount ACGT; echo "exit status: $?"
./bin/gccount: error while loading shared libraries: libseqgc.so.1: cannot open shared object file: No such file or directory
exit status: 127
$ ldd bin/gccount | grep seqgc
	libseqgc.so.1 => not found
$ LD_LIBRARY_PATH=$PWD/lib ./bin/gccount ACGT
ACGT	0.500
$ gcc main.o -Llib -lseqgc -Wl,-rpath,'$ORIGIN/../lib' -o bin/gccount
$ readelf -d bin/gccount | grep -E "NEEDED|RUNPATH"
 0x0000000000000001 (NEEDED)             Shared library: [libseqgc.so.1]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000001d (RUNPATH)            Library runpath: [$ORIGIN/../lib]
$ ldd bin/gccount | grep seqgc
	libseqgc.so.1 => /tmp/claude-0/s/818211934517/scratchpad/b76/cl/t2/bin/../lib/libseqgc.so.1 (0x00007f60e8534000)
$ ./bin/gccount ACGT
ACGT	0.500
```

`-lseqgc` found `lib/libseqgc.so` at link time (`-L` is a link-time search path only), and the executable recorded the library's versioned name, `libseqgc.so.1` (its soname), as `NEEDED`. At start-up the loader searches for each needed library without a slash in its name in this order: the executable's `DT_RPATH` (only if it has no `DT_RUNPATH`; deprecated), the directories in `LD_LIBRARY_PATH`, those in `DT_RUNPATH`, the cache `/etc/ld.so.cache`, then the default directories such as `/lib` and `/usr/lib`; `$ORIGIN` in a run path expands to the directory containing the executable.[^ldso] Hence the three outcomes above: not found (exit status 127), found through `LD_LIBRARY_PATH`, found through a run path relative to the binary, which keeps working when `bin/` and `lib/` are moved together. `ldd` shows the loader's decisions without running the program.

### make: rebuild what changed

```make
CC      = gcc
CFLAGS  = -O2 -Wall

bin/gccount: main.o lib/libseqgc.so
	mkdir -p bin
	$(CC) main.o -Llib -lseqgc -Wl,-rpath,'$$ORIGIN/../lib' -o $@

lib/libseqgc.so: gc.o
	mkdir -p lib
	$(CC) -shared -Wl,-soname,libseqgc.so.1 -o lib/libseqgc.so.1 $<
	ln -sf libseqgc.so.1 $@

main.o: src/main.c src/gc.h
	$(CC) $(CFLAGS) -c $< -o $@

gc.o: src/gc.c src/gc.h
	$(CC) $(CFLAGS) -fPIC -c $< -o $@

.PHONY: clean
clean:
	rm -f main.o gc.o bin/gccount lib/libseqgc.so lib/libseqgc.so.1
```

Each rule names a target, the files it depends on, and the commands (indented with a tab) that build it.[^ms20meta] As the echoed commands show, `$@` stands for the target and `$<` for the first dependency:

```console
$ make
gcc -O2 -Wall -c src/main.c -o main.o
gcc -O2 -Wall -fPIC -c src/gc.c -o gc.o
mkdir -p lib
gcc -shared -Wl,-soname,libseqgc.so.1 -o lib/libseqgc.so.1 gc.o
ln -sf libseqgc.so.1 lib/libseqgc.so
mkdir -p bin
gcc main.o -Llib -lseqgc -Wl,-rpath,'$ORIGIN/../lib' -o bin/gccount
$ make
make: 'bin/gccount' is up to date.
$ touch src/gc.c && make
gcc -O2 -Wall -fPIC -c src/gc.c -o gc.o
mkdir -p lib
gcc -shared -Wl,-soname,libseqgc.so.1 -o lib/libseqgc.so.1 gc.o
ln -sf libseqgc.so.1 lib/libseqgc.so
mkdir -p bin
gcc main.o -Llib -lseqgc -Wl,-rpath,'$ORIGIN/../lib' -o bin/gccount
```

After touching `gc.c`, `main.o` was not recompiled; touching `src/gc.h`, a dependency of both objects, makes `make -n` (print without running) list all seven commands again. The same mechanism makes `make` a simple pipeline runner for analysis files, the role [[Workflow Management System|workflow managers]] generalize.

### CMake: configure, build, install

```cmake
cmake_minimum_required(VERSION 3.16)
project(gccount LANGUAGES C)

add_library(seqgc SHARED src/gc.c)
set_target_properties(seqgc PROPERTIES VERSION 1.0 SOVERSION 1)
target_include_directories(seqgc PUBLIC src)

add_executable(gccount src/main.c)
target_link_libraries(gccount PRIVATE seqgc)

install(TARGETS gccount seqgc)
```

`cmake -S <source> -B <build>` generates the build system in a separate build directory (created if missing), `-D` sets cache entries such as `CMAKE_BUILD_TYPE`, `cmake --build` runs the build (optionally in parallel) and `cmake --install` installs.[^cmake] With CMake 3.28:

```console
$ cmake -S . -B build -DCMAKE_BUILD_TYPE=Release | tail -3
-- Configuring done (0.2s)
-- Generating done (0.0s)
-- Build files have been written to: /tmp/claude-0/s/818211934517/scratchpad/b76/cl/cm/build
$ cmake --build build -j 4
[ 25%] Building C object CMakeFiles/seqgc.dir/src/gc.c.o
[ 50%] Linking C shared library libseqgc.so
[ 50%] Built target seqgc
[ 75%] Building C object CMakeFiles/gccount.dir/src/main.c.o
[100%] Linking C executable gccount
[100%] Built target gccount
$ ./build/gccount ACGT && readelf -d build/gccount | grep RUNPATH
ACGT	0.500
 0x000000000000001d (RUNPATH)            Library runpath: [/tmp/claude-0/s/818211934517/scratchpad/b76/cl/cm/build:]
$ cmake --install build --prefix $PWD/inst | tail -4
-- Set non-toolchain portion of runtime path of "/tmp/claude-0/s/818211934517/scratchpad/b76/cl/cm/inst/bin/gccount" to ""
-- Installing: /tmp/claude-0/s/818211934517/scratchpad/b76/cl/cm/inst/lib/libseqgc.so.1.0
-- Installing: /tmp/claude-0/s/818211934517/scratchpad/b76/cl/cm/inst/lib/libseqgc.so.1
-- Installing: /tmp/claude-0/s/818211934517/scratchpad/b76/cl/cm/inst/lib/libseqgc.so
$ inst/bin/gccount ACGT
inst/bin/gccount: error while loading shared libraries: libseqgc.so.1: cannot open shared object file: No such file or directory
$ cmake -S . -B build -DCMAKE_INSTALL_RPATH='$ORIGIN/../lib' > /dev/null && cmake --build build > /dev/null && cmake --install build --prefix $PWD/inst > /dev/null
$ readelf -d inst/bin/gccount | grep RUNPATH
 0x000000000000001d (RUNPATH)            Library runpath: [$ORIGIN/../lib]
$ inst/bin/gccount ACGT
ACGT	0.500
```

The binary in the build tree carried a run path to the build directory; installation removed it, so the installed tool failed to start until an install run path was requested. This is the most common way a freshly installed tool "cannot open shared object file" when it lives outside the system directories.

### Building a tool on a cluster, without root

1. Read the project's `INSTALL` or `README`: build system, required libraries, options.
2. Load the compiler and libraries the project needs as environment modules, and record their versions.[^hpc]
3. Build out of source (`-B build`) and install under a prefix you own (`--prefix $HOME/.local` or a project directory); never into system directories.
4. Make shared libraries findable by the binary itself (an install run path such as `$ORIGIN/../lib`) rather than by a global `LD_LIBRARY_PATH` in your shell start-up file, which every other program would inherit.
5. Test with `ldd` and a small run, then note the exact commands (or a container recipe) so the build can be repeated ([[Reproducibility]]).

## Advanced (L3)

**Position-independent code.** A shared library is mapped at a different address in each process, so its code must work at any address: compiled with `-fPIC`, it reaches global data and external functions through tables filled in at load time.[^csapp7] That is why `gc.o` was compiled with `-fPIC` before going into `libseqgc.so`, and why the same physical pages of a library can be shared by all processes ([[Virtual Memory]]).

**C library versions.** A binary also depends on versioned symbols of the C library:

```console
$ objdump -T bin/gccount | grep -o "GLIBC_[0-9.]*" | sort -uV
GLIBC_2.2.5
GLIBC_2.3.4
GLIBC_2.34
$ ldd --version | head -1
ldd (Ubuntu GLIBC 2.39-0ubuntu8.13) 2.39
```

Built here, `gccount` requires symbols versioned up to `GLIBC_2.34`; a compute node with an older glibc lacks them. Build on the oldest system you target, or ship the tool with its own environment in a [[Container]].

**Calling compiled code from Python.** `ctypes` loads a shared library and calls its functions; arguments and return types must be declared, since by default a function is assumed to return a C `int`.[^pyctypes] The computational section builds the GC function as a library and calls it.

## Mathematical representation

A build is a directed acyclic graph $G = (V, E)$ whose vertices are files and whose edge $u \to t$ means "target $t$ depends on $u$". With $m(x)$ the modification time of file $x$, `make` rebuilds a target when it is missing or older than one of its dependencies, after bringing those up to date first:[^ms20meta]

$$\text{rebuild}(t) \iff t \text{ missing} \;\lor\; \exists\, u \to t : \text{rebuild}(u) \lor m(u) > m(t).$$

> [!tip] In plain words
> Read $\lor$ as "or" and $\exists$ as "there is at least one". Changing one source file sets off a chain: the file built from it is now older, so it is rebuilt, and so is everything that depends on that file.

Visiting targets in a topological order of $G$ guarantees that dependencies are built first, and targets with no path between them can be built concurrently (`cmake --build -j`), a case of task parallelism ([[Parallel Computing]]). Symbol resolution is a matching: every undefined symbol $s$ of the inputs must map to exactly one definition $\delta(s)$ among the inputs; no definition gives "undefined reference", two strong definitions give a "multiple definition" error.[^csapp7]

## Computational representation

Building the GC function as a shared library and calling it from Python (needs `gcc`):

```python
import ctypes, pathlib, subprocess

pathlib.Path("gc.c").write_text(
    "#include <stddef.h>\n"
    "double gc_fraction(const char *seq, size_t n) {\n"
    "    size_t gc = 0;\n"
    "    for (size_t i = 0; i < n; i++)\n"
    "        if (seq[i] == 'G' || seq[i] == 'C') gc++;\n"
    "    return n ? (double)gc / n : 0.0;\n"
    "}\n")
subprocess.run(["gcc", "-O2", "-shared", "-fPIC", "-o", "libseqgc.so", "gc.c"], check=True)

lib = ctypes.CDLL("./libseqgc.so")                  # dlopen: the dynamic loader, called from Python
lib.gc_fraction.argtypes = [ctypes.c_char_p, ctypes.c_size_t]
lib.gc_fraction.restype = ctypes.c_double           # without this, ctypes assumes int
seq = b"GATTACAGGCC"
print(lib.gc_fraction(seq, len(seq)))
lib.gc_fraction.restype = ctypes.c_int
print("with the wrong restype:", lib.gc_fraction(seq, len(seq)))
lib.gc_fraction.restype = ctypes.c_double
```

```text
0.5454545454545454
with the wrong restype: 1
```

With the wrong declaration, Python read an integer register the function never set: a meaningless value and no error. The loader, the symbols and the types are the same as for a C caller; only the checks are gone.

## Worked example

> [!example] "It compiled on my laptop, it fails on the cluster"
> A colleague builds a tool with CMake on a login node, installs it with `--prefix $HOME/tools`, and the job script fails with `error while loading shared libraries: libseqgc.so.1: cannot open shared object file`.
>
> 1. **Stage.** The message comes from the loader at start-up: compilation and linking succeeded. The exit status is 127, the code bash also uses for a command not found ([[Process (Computing)]]), so check the message, not only the number.
> 2. **Diagnosis.** `ldd $HOME/tools/bin/gccount` shows `libseqgc.so.1 => not found`; `readelf -d` shows no `RUNPATH`: the install step removed the build-tree run path, exactly as in the CMake session above.
> 3. **Quick fix.** `export LD_LIBRARY_PATH=$HOME/tools/lib:$LD_LIBRARY_PATH` in the job script: works, but every program the job starts inherits it.
> 4. **Durable fix.** Reconfigure with `-DCMAKE_INSTALL_RPATH='$ORIGIN/../lib'` and reinstall: the binary now finds its library relative to itself, wherever `tools/` is copied.
> 5. **Also check** that the job loads the same compiler and library modules as the build did; a library from a different module version can be found and still fail at the first missing symbol.

## Common misconceptions

> [!warning] "It linked, so it will run"
> `-L` paths exist only at link time. The executable stores the names of its libraries, not their locations; at run time the loader searches again, with its own rules.[^ldso]

> [!warning] "If the loader found a library with the right name, it is the right library"
> A first version of the example library was named `libgc.so.1`. The system already had a `libgc.so.1` (package `libgc1`) in a system directory, so `ldd` showed `libgc.so.1 => /lib/x86_64-linux-gnu/libgc.so.1` and the program died with `symbol lookup error: ./bin/gccount: undefined symbol: gc_fraction`. Check the path `ldd` reports, not only that it reports one; give your libraries distinctive names.

> [!warning] "Setting `LD_LIBRARY_PATH` in `.bashrc` is the fix"
> It applies to every program you run, takes precedence over the run paths that binaries carry, and silently changes which library other tools load.[^ldso] Use it for a quick test; fix the binary's run path or use modules or containers for the durable solution.

> [!warning] "Order of `-l` flags does not matter"
> For static archives it does: `gcc -L. -lgc main.o` failed and `gcc main.o -L. -lgc` worked, because the linker only takes archive members for references it has already seen.[^csapp7]

## Exercises

> [!question] Exercise 1 (L2)
> Name the stage (compile, link, load, run) and the first command to type for each message: (a) `undefined reference to 'hts_open'`; (b) `error while loading shared libraries: libhts.so.3: cannot open shared object file`; (c) `symbol lookup error: undefined symbol: gc_fraction`; (d) `fatal error: htslib/sam.h: No such file or directory`.

> [!success]- Solution
> (a) Link: no library that defines `hts_open` was given, or it came before the objects; check the link line (`-lhts` after the objects, `-L` pointing to it). (b) Load: the binary needs `libhts.so.3` and the loader's search failed; `ldd ./tool`, then add a run path or the right module. (c) Load or run: a library with the needed name was found but does not define the symbol (wrong library or wrong version); `ldd` to see which file was picked. (d) Compile, in the preprocessor: the header's directory is missing from the include path; add `-I/prefix/include` or load the library's module.

> [!question] Exercise 2 (L2)
> With the Makefile above, list the commands `make` runs after `touch src/main.c`, and explain why `lib/libseqgc.so` is untouched.

> [!success]- Solution
> `main.o` depends on `src/main.c`, now newer, so `gcc -O2 -Wall -c src/main.c -o main.o` runs; `bin/gccount` depends on `main.o`, now newer, so `mkdir -p bin` and the link command run. `gc.o` depends only on `src/gc.c` and `src/gc.h`, both older than `gc.o`, so neither it nor the library is rebuilt. Incremental rebuilds are why large C++ projects split code into many files.

> [!question] Exercise 3 (L2)
> Explain the search order that makes `LD_LIBRARY_PATH` override a binary's `RUNPATH`, and say what changes for a binary that has a (deprecated) `RPATH` instead.

> [!success]- Solution
> The loader tries `DT_RPATH` (only when there is no `DT_RUNPATH`), then `LD_LIBRARY_PATH`, then `DT_RUNPATH`, then the cache and the default directories.[^ldso] Modern linkers write `RUNPATH`, which comes after `LD_LIBRARY_PATH`, so a user's environment can redirect the binary, which is useful for testing and dangerous when forgotten. An old-style `RPATH` is searched before `LD_LIBRARY_PATH`, so the environment cannot override it.

> [!question] Exercise 4 (L3, computational)
> Using the library built in the computational section, compare the speed of computing the GC fraction of a 10 Mb toy sequence with a pure-Python loop and with the C function.

> [!success]- Solution
> ```python
> import random, time
>
> random.seed(0)
> big = "".join(random.choices("ACGT", k=10_000_000)).encode()     # toy sequence, 10 Mb
> t = time.perf_counter(); py = sum(c in b"GC" for c in big) / len(big); t_py = time.perf_counter() - t
> t = time.perf_counter(); cc = lib.gc_fraction(big, len(big)); t_c = time.perf_counter() - t
> print(f"Python loop: {py:.6f} in {t_py:.3f} s | C via ctypes: {cc:.6f} in {t_c * 1e3:.1f} ms | ratio {t_py / t_c:.0f}")
> ```
> ```text
> Python loop: 0.500057 in 0.394 s | C via ctypes: 0.500057 in 7.2 ms | ratio 55
> ```
> Same answer, 55 times faster: the C loop compiles to a few machine instructions per base, while each Python iteration creates objects and dispatches bytecode. The call overhead of `ctypes` is paid once per call, so it pays for long sequences and not for millions of short ones; this is the reason bioinformatics libraries keep their inner loops in compiled code ([[Vectorization]]).

## Mastery checklist

- [ ] 1 Recognized: I can name the stages from source to process and say what an object file, a static library and a shared library are.
- [ ] 2 Understood: I can explain symbol resolution, link order, sonames and the loader's search order.
- [ ] 3 Practiced: I can compile and link a small C program by hand, write a Makefile with correct dependencies, and build and install a CMake project under a prefix.
- [ ] 4 Applied: I have built a real bioinformatics tool from source on a server without root and fixed its shared-library errors with run paths or modules.
- [ ] 5 Explained: I can teach position-independent code, symbol versioning and why containers or package managers often replace building from source.

## References

[^csapp7]: [[Computer Systems - A Programmer's Perspective (Bryant)]], 3rd ed., ch. 7 "Linking".
[^ldso]: [[Linux man-pages]], `ld.so(8)` (release 6.7).
[^ms20meta]: [[MIT - The Missing Semester of Your CS Education]], earlier (2020) edition, lecture "Metaprogramming" (build systems and `make`).
[^cmake]: [[CMake Documentation]], `cmake(1)`.
[^hpc]: [[HPC Carpentry - Introduction to High-Performance Computing]], "Accessing software via modules".
[^pyctypes]: [[Python Documentation]], Library Reference, `ctypes`.
