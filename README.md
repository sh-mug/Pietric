# Pietric

English | [日本語](README.ja.md)

**The fastest compiler for Piet**: programs run 5–130× faster than with [PietCC](https://github.com/pwang00/pietcc) and 150–4,900× faster than with the [npiet](https://www.bertnase.de/npiet/) interpreter ([benchmarks](bench/README.md)).

![A Piet program compiled and run with Pietric](docs/demo.gif)

Pietric is a C++-centric compiler for the Piet programming language. Piet is an esoteric, stack-based language where programs are painted as abstract images. This compiler uses LLVM IR as its intermediate representation and then generates machine code. The Piet stack and I/O are implemented directly in the generated IR, so LLVM's optimizer can see through every operation, and the resulting program needs nothing but the C library (with the POSIX functions `read`, `write` and `isatty`).

## Performance

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/benchmark-dark.svg">
  <img alt="Run times of a Brainfuck interpreter written in Piet" src="docs/benchmark-light.svg">
</picture>

Each row below is one Piet program with the same input for every implementation; times are in seconds, lower is better. [bench/README.md](bench/README.md) has the results of all the benchmarks.

| Program | **Pietric** | PietCC | npiet | rpiet | piet_programming_language |
|---|---|---|---|---|---|
| Brainfuck interpreter in Piet, running `squares.b` | **0.095** | 5.5 † | 144 | 12.3 | 207 |
| Ackermann function A(3, 12) | **0.343** | 43.5 | > 600 | > 600 | > 600 |
| Takeuchi function tak(26, 16, 8) | **0.589** | 6.21 | 292 | 127 | > 600 |
| Primes up to 500,000 by trial division | **0.173** | 5.73 | 270 | 68.4 | > 600 |
| Printing 10⁷ numbers | **0.155** | 0.79 | 24.0 | 7.47 | 240 |

Pietric and PietCC are compilers (the times are those of the compiled programs); [npiet](https://www.bertnase.de/npiet/), [rpiet](https://github.com/tessi/rpiet) and [piet_programming_language](https://github.com/your-diary/piet_programming_language) are interpreters. † PietCC without optimization: with `--o2` it did not finish compiling in 30 minutes. Runs were stopped after 600 s. Measured on an Intel Core i5-12400; see [bench/README.md](bench/README.md) for the details and for how to run them yourself.

## Building the Compiler

### With Docker

The Docker image comes with LLVM 20. Build it, then compile and run a program in the current directory:
```bash
docker build -t pietric .
docker run --rm -i -v "$PWD:/work" pietric run program.png
```
or only compile it (the executable runs on Linux):
```bash
docker run --rm -v "$PWD:/work" -u "$(id -u):$(id -g)" pietric program.png -o program
```

### From Source

> [!NOTE]
> Make sure that the environment variable `LLVM_DIR` is set to the directory where your LLVM installation's configuration files reside. This is required by CMake to locate LLVM properly.

This project uses CMake as its build system. To build the compiler:

1. **Create a Build Directory**  
   In the root directory of the project, create and change into a new build folder:
   ```bash
   mkdir build
   cd build
   ```

2. **Run CMake**  
   Configure the project using CMake:
   ```bash
   cmake ..
   ```
   (or `cmake .. -DLLVM_DIR=/path/to/lib/cmake/llvm`)

3. **Build the Project**  
   Compile the source files:
   ```bash
   make
   ```

This produces the compiler `Pietric` in the build directory (a Release build unless `CMAKE_BUILD_TYPE` says otherwise).

## Using the Compiler

Pietric takes a Piet program, either an image (PNG, GIF or BMP) or a text file of whitespace-separated hex colour codes, and compiles it into an executable:
```bash
./Pietric path/to/program.png -o program
./program
```
Behind the scenes Pietric runs LLVM's `opt` and `llc` (those of the LLVM it was built with, or else the ones on the `PATH`) to optimize the program and generate machine code for the host, and links it with the C compiler `cc`; the program needs only the C library.

Options:

| Option | Effect |
|---|---|
| `-o <file>` | Output file. Default: `a.out` (or `<program>.ll` / `<program>.o` with `--emit-llvm` / `-c`) |
| `-O0` … `-O3` | Optimization level (default `-O2`). `-O0` compiles fastest, which helps with very large programs |
| `--emit-llvm` | Write LLVM IR, after optimization at the chosen level, instead of an executable |
| `-c` | Write an object file instead of an executable |
| `--cc=<program>` | C compiler used for linking (default `cc`) |
| `-march=<cpu>` | Generate code for the given CPU, e.g. `-march=native` for this machine's or `-march=x86-64-v3`. Faster where loops vectorize, but the executable may not run on older CPUs. Default: any CPU of the host's architecture |
| `-v` | Report the codel size detected in an image |

The IR from `--emit-llvm` can also be built with LLVM's tools, for example:
```bash
./Pietric -O0 --emit-llvm program.png -o program.ll
opt -O3 program.ll -S -o optimized.ll
llc optimized.ll -relocation-model=pic -filetype=obj -o program.o
cc program.o -o program
```

## Optimization

Pietric does as much as it can at compile time, and lays out the rest so that LLVM can keep the Piet stack in registers:

- **Static analysis of the image**: the image becomes a graph of program states (a color block with a DP and a CC), with exits, white slides and blocked edges all resolved at compile time. An analysis over the graph then finds the values that are always on top of the stack, so that a roll by pushed constants becomes a renaming and checks such as division by zero disappear.
- **The stack in registers**: each state is compiled once for every stack depth it is reached with (up to 16), so the depth is a constant and every stack value is an SSA value; `tests/cases/pietric.png` folds into seven writes of `pietric`. Deeper stacks keep their top 8 values in registers and only the rest on a heap buffer, where a roll that takes a value from deep in the stack leaves a hole for the next roll to put it back in.
- **Very large programs**: past a budget of copies, and after a roll by a depth out of range, which programs seldom make, the code keeps the stack on the heap and is split into functions of a few hundred states, so that LLVM never sees one huge function.

## Semantics

Pietric follows the [Piet specification](https://www.dangermouse.net/esoteric/piet.html). Where the specification leaves a choice, Pietric behaves as follows:

- Values are 32-bit signed integers; arithmetic wraps around on overflow.
- The stack grows as needed. If memory runs out, the program reports it on stderr and exits with status 1.
- A command that needs more values than the stack holds is ignored, as the specification prescribes for operations that cannot be performed.
- `divide` truncates towards zero. `mod` gives a result with the sign of the divisor (the top value). Division or modulo by zero is ignored and leaves both operands on the stack, as the specification recommends.
- `roll` with a negative depth, or a depth greater than the number of remaining values, is ignored and leaves its two arguments on the stack.
- `pointer` turns the DP clockwise by the popped value modulo 4 (anticlockwise for negative values); `switch` toggles the CC the absolute value of the popped value times.
- `in(number)` skips whitespace and reads an optionally signed decimal integer; `in(char)` reads one byte. If nothing can be read (end of input, or no number at the current position), nothing is pushed. `out(char)` writes the low byte of the value.
- Output is buffered in the program and written out when 64 KiB have accumulated, before the program reads more input from stdin (input is read up to 64 KiB at a time, so a program waits for input only after its output has been written), and when it ends; if stdout is a terminal, also after each newline. A program that is killed loses the output it has not written out yet.
- Sliding through white codels follows the 2008 clarification of the specification: the program terminates when it would retrace its route within a white region.
- The program starts at the top-left codel; if it is black or white, the compiled program does nothing.
- All colors other than the 20 Piet colors are treated as one extra color: its codels form blocks like any other color, but moving into or out of them never executes a command.

## Testing

End-to-end tests compile the programs in `tests/cases/`, run them and check their output; from the build directory, run `ctest --output-on-failure`. See [tests/README.md](tests/README.md) for more.

## File Structure

```
Pietric/
├── CMakeLists.txt         # CMake build configuration file
├── Dockerfile             # Docker image with Pietric and LLVM 20
├── README.md              # This documentation file
├── README.ja.md           # This documentation in Japanese
├── .gitignore             # Files/directories ignored by git
├── include/
│   ├── PietTypes.h        # Definitions for Piet colors, DP/CC, and commands
│   ├── Utils.h
│   ├── Parser.h    
│   ├── Graph.h  
│   ├── IRBuilder.h  
│   ├── Runtime.h  
│   └── Backend.h  
├── src/
│   ├── main.cpp        # Command-line driver: parses the options and runs the stages below
│   ├── Utils.cpp       # Utility functions (e.g., hex string conversion)
│   ├── Parser.cpp      # Parses input files (text files with hex codes or BMP/PNG/GIF images)
│   ├── ImageLoader.cpp # Loads images using the stb_image library
│   ├── Graph.cpp       # Builds the execution graph according to Piet’s DP and CC rules
│   ├── IRBuilder.cpp   # Generates LLVM IR from the execution graph, with the stack operations inline
│   ├── Runtime.cpp     # Support functions emitted into the generated module (stack growth, roll, I/O)
│   └── Backend.cpp     # Optimizes the module, generates machine code and links the executable
├── tests/
│   ├── run_tests.sh    # Compiles, runs and checks every program in cases/
│   ├── gen_cases.py    # Generates the text-format test programs in cases/
│   ├── cases/          # Test programs with their expected output (and input)
│   └── README.md       # How to run and add tests
├── bench/
│   ├── run.py          # Runs the benchmarks on Pietric and other Piet implementations
│   ├── programs.py     # Generates the benchmark programs
│   └── README.md       # Benchmark details and how to run them
└── docs/
    ├── demo.gif        # The demo above, made by make_demo.sh from demo.tape
    └── benchmark-*.svg # The benchmark chart above (light and dark), made by make_chart.py
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Acknowledgements

- **Piet Language:** Invented by David Morgan-Mar.
- **LLVM:** For providing a robust compiler framework.
- **stb_image:** For easy image loading.
