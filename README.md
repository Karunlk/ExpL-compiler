# ExpL Compiler

This repository contains a compiler for ExpL (Experimental Language), written in C with LEX and YACC as part of an academic compiler laboratory course. The compiler translates ExpL source programs into XSM assembly, translates symbolic labels, and can run the resulting program on the XSM simulator.

The implementation is organized in stages from `stage0` through `stage8`. The latest implementation in `stage8` supports the language features covered in the compiler lab, including:

- Integer and string types
- Global, local, and function parameter declarations
- Arrays
- Arithmetic, logical, and comparison expressions
- `if`, `while`, `repeat-until`, `do-while`, `break`, and `continue`
- Functions with argument passing and return values
- User-defined types and fields
- Heap operations: `initialize`, `alloc`, `free`, and `null`
- Dynamically allocated objects
- Classes and inheritance with `class`, `extends`, `self`, `new`, and `delete`
- Virtual dispatch for class methods
- Method overloading in the stage 8 examples
- Lexical analysis, parsing, semantic checking, abstract syntax tree construction, code generation, and label translation

## Reference

The ExpL specification, XSM application binary interface, compiler-roadmap instructions, and examples are provided by the [NITC Compiler Lab website](https://silcnitc.github.io/). The relevant XSM installation instructions are in the [EXPL NIT-C installation guide](https://silcnitc.github.io/expl-docs/install/).

## Requirements

The project is intended for Unix-like systems. Install the C compiler, build tools, Flex, Bison, and XSM dependencies:

```bash
sudo apt update
sudo apt install build-essential flex bison libfl-dev libreadline-dev libc6-dev
```

On Fedora-based systems, the corresponding packages are:

```bash
sudo dnf install gcc make flex flex-devel bison byacc readline-devel
```

## Installing `xsm_expl`

The repository includes an `xsm_expl` directory for running compiled programs. It is also useful to keep a separate clone from the official source:

```bash
git clone https://github.com/silcnitc/xsm_expl.git
cd xsm_expl
make
cd xfs-interface
./init
```

If `make` fails with `cannot find -ll`, install `libfl-dev` on Ubuntu or `flex-devel` on Fedora, then change `-ll` to `-lfl` in `xsm_dev/Makefile` if required. Warnings during compilation can usually be ignored.

For this repository, XSM and the compiler tooling are expected to be available as follows:

- Build output is generated under the selected stage directory.
- The simulator executable is `xsm_expl/xsm`.
- The runtime library is `xsm_expl/library.lib`.
- The compiler script automatically runs stage 8 programs after code generation.

For shells other than Bash or POSIX `sh`, XSM's executable script may need a shebang. For example:

```bash
#!/usr/bin/env bash
```

as the first line of `xsm_expl/xsm`.

## Building and running

The top-level script builds and runs a stage 8 target:

```bash
./compile.sh exe1
./compile.sh task1
./compile.sh task2
```

The script uses `stage8/<target>/input.expl` as input and attempts to execute `stage8/<target>/output.xsm` with XSM. For example, each target directory has this general structure:

```text
stage8/
  exe1/
    exe1.l
    exe1.y
    exe1.c
    exe1.h
    input.expl
  task1/
  task2/
```

You can also build a stage manually. For example:

```bash
cd stage8/exe1
lex exe1.l
yacc -d exe1.y
gcc lex.yy.c y.tab.c -lfl -o a.out
./a.out input.expl
lex label_translate.l
gcc lex.yy.c -o label_translate
./label_translate output.o
cd ../../xsm_expl
./xsm -l ./library.lib -e ../stage8/exe1/output.xsm
```

## Windows notes

Windows is not the primary supported environment. For WSL or a Unix-like environment, use the Linux instructions above. If Flex source files are copied directly to a native Windows setup, add `/r` to regular expressions where required (for example, in whitespace or line-ending rules).
