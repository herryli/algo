# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **multi-language data structures and algorithms learning collection** (50 Must-Know Code Implementations). It contains standalone algorithm/data-structure implementations in 12+ languages. There are **no services, APIs, or deployable applications** — each file is self-contained.

### Available languages and how to run them

| Language | Run command | Test command | Notes |
|----------|------------|-------------|-------|
| Python | `python3 <file>.py` | `python3 -m pytest <file>.py -v` | Many files have `test_*` functions compatible with pytest |
| Go | N/A | `GO111MODULE=off go test -v` (from the package dir) | Must use `GO111MODULE=off` — there is no `go.mod`; each directory is a separate package |
| Rust | `rustc <file>.rs -o /tmp/out && /tmp/out` | N/A | Standalone files, no Cargo project |
| C | `gcc -o /tmp/out <file>.c && /tmp/out` | N/A | Some files depend on `.h` headers in the same directory |
| C++ | `g++ -o /tmp/out <file>.cpp && /tmp/out` | N/A | Also `.cc` extension files present |
| Java | `javac <file>.java -d /tmp/java_out && java -cp /tmp/java_out <package>.<Class>` | N/A | Files use `package` declarations — compile with `-d` and run with fully qualified class name |
| JavaScript | `node <file>.js` | N/A | Standalone scripts |
| TypeScript | `tsc <file>.ts && node <file>.js` | N/A | Requires global `typescript` (`npm install -g typescript`) |

### Languages not available in the default VM image

PHP, Swift, C#/.NET, Scala/sbt, Kotlin, and Objective-C compilers/runtimes are **not pre-installed**. Install them on demand if needed.

### Key gotchas

- **Go**: No `go.mod` exists. Always set `GO111MODULE=off` when running `go test` or `go build` in any Go subdirectory.
- **Java**: All Java files declare a `package` (e.g., `package array;`). You must compile with `-d <outdir>` and run using the fully qualified class name.
- **TypeScript**: `typescript` must be installed globally (`npm install -g typescript`) to use `tsc`.
- **Lint/formatting**: There is no centralized linter configuration. Individual files are standalone.
