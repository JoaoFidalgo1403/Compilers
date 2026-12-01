# Compilers: TIL Compiler

Project for the **Compilers (Com)** course at Instituto Superior Técnico, 2023/2024.

A compiler for **TIL**, a small programming language designed for the course, written in **C++** with **Flex** and **Bison**. It reads a TIL program, checks it, and generates **x86 assembly** that is assembled and linked into a native executable.

## Course Objectives

- Learn compiler design, focusing on deterministic language analysis and code generation
- Specify lexical, syntactic and semantic analysis with dedicated tools, and understand how those parsers work
- Build a compiler that parses a language and produces executable code
- Apply the same ideas to other problems that need deterministic analysis

## The TIL Language

TIL uses a Lisp-like syntax where everything is written in parentheses. It has `int`, `double`, `string` and pointer types, **functions as values** that can be stored in variables and passed around, global and local variables, loops with `stop` and `next`, conditionals, input and output, and memory allocation.

```lisp
(public int x 10)
(var f (function (void) (int x 3) (println x)))
(program
  (f)
  (println x)
  (return 0)
)
```

This prints `3` (the function's local `x`) and then `10` (the global `x`).

Our version also adds four constructs that apply a function to the elements of a vector: over a range of positions (`with`, `sweep`), to a number of elements unless a condition holds (`unless`), or to the elements that satisfy a condition (`iterate`).

## How the Compiler Works

```
source.til → Scanner → Parser → AST → Type checker → Code generator → x86 assembly → executable
```

| Stage | File | What it does |
|---|---|---|
| **Scanner** | `til_scanner.l` (Flex) | Splits the source into tokens: keywords, identifiers, numbers, strings, comments |
| **Parser** | `til_parser.y` (Bison) | Checks the grammar and builds an abstract syntax tree, with one node type per construct (`ast/`) |
| **Type checker** | `targets/type_checker.cpp` | Works out the type of every expression and rejects invalid programs (wrong types, undeclared names, bad calls) |
| **Frame size calculator** | `targets/frame_size_calculator.cpp` | Works out how much stack space each function needs for its local variables |
| **Code generator** | `targets/postfix_writer.cpp` | Walks the tree and emits stack-machine instructions, which are translated into x86 assembly |
| **XML writer** | `targets/xml_writer.cpp` | Prints the syntax tree as XML, used to check the parser (first delivery) |

Each stage after the parser is a **visitor** over the syntax tree, so new stages can be added without changing the tree classes.

## Building and Testing

The compiler builds on **CDK** and **RTS**, the compiler and runtime libraries provided by the course, which must be installed first. Then:

```bash
cd til
make
./til -o program.asm program.til     # compile TIL to assembly
yasm -felf32 program.asm             # assemble
ld -m elf_i386 -o program program.o -lrts   # link with the runtime library
./program
```

The `tests/` folder has **132 test programs** with their expected outputs, covering every part of the language. `check-expected.sh` compiles, assembles, links and runs them all and compares the output with the expected one, and `check-parser.sh` checks the parser on its own.

## Repository Structure

```
til/
├── til_scanner.l       # Lexical analysis (Flex)
├── til_parser.y        # Grammar and syntax tree construction (Bison)
├── ast/                # Syntax tree node types
└── targets/            # Type checker, frame size calculator, code and XML generators
tests/                  # 132 TIL programs and their expected outputs
check-expected.sh       # Runs the full test suite
check-parser.sh         # Runs the parser tests
```
