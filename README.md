# Scrooge Programming Language (v2.32)

Repository status: **Scrooge v2.32**.

Scrooge is a small concatenative (postfix) language whose compiler checks every word's stack effect, types and argument order before it builds a native program through C. It is designed to be written by language models: one required, explicit, checked form for each thing.

## Start here: how to learn Scrooge

**First, in your project directory: `scroogec_fast --init`** (the compiler is `compiler/scroogec_fast`). It writes `AGENTS.md`, the rules most often broken, and `CLAUDE.md`, which points Claude Code to it. Coding agents send that file with every request and keep it after their context is compacted, so the rules stay with you when what you read below is gone. An existing file is never replaced: the digest is added to it. An agent already running sees it from its next session (opencode) or its next compaction (Claude Code). Keep your project's own state in its `This project` section as you go: how to build and run it, the command line it must accept, what is done and what is next.

Scrooge is new to you, and nothing you know from other languages tells you its rules. Spend the first part of a task learning it, in this order; the reading is about 140 KB (35k tokens), and it pays for itself in fewer rejected builds.

1. **The rules: [`spec/scrooge_spec.md`](spec/scrooge_spec.md), Part I** (sections 1 to 10, 42 KB), once, end to end. Every rule a program needs, each with an example and the error the checker gives when it is broken. It is the context for everything after it. Part II (the reference: every primitive, the library, every error class, files, arguments) is for looking things up later; do not read it now.
2. **The method: [`spec/scrooge_skill.md`](spec/scrooge_skill.md), sections 0 to 2f** (40 KB): how to design, build and test a program in small words, how stack effects add up, frames and loops, the shape of a large program and what to avoid. Coming from Go, read 0e. Read the rest when the task reaches it: 3 to 6 (data, numbers, the library, files, arguments), 7 (the failure checklist), 8 to 8c (the compiler's commands, `--edit`, changing a program you did not write), 9 (debugging), 10 (long runs).
3. **The library, through its index**: skill guide section 0d (which words do which job), and [`library/vec.sg`](library/vec.sg) as an example of a lexicon (its header gives its layout and costs). Do not read the other lexicons; look words up when you need them: `--lookup NAME`, `--apropos TERMS`, or section R8 of the spec.
4. **The cheat sheet: [`spec/scrooge_cheatsheet.md`](spec/scrooge_cheatsheet.md)** (12 KB): everything above on one screen, with the mistakes that cost the most. Keep it at hand.
5. **A program like yours**, with its design: [`examples/wavstat/`](examples/wavstat/) (a file read as a stream, four modules) or [`examples/tiny/`](examples/tiny/) (an interpreter: tokens, a tree, a parser, errors with positions), each with its design notes (`examples/wavstat/DESIGN.md`, `examples/tiny/DESIGN.md`).
6. **Check yourself: [`learn/`](learn/)**. Ten small programs: predict what each prints, then run it, before you write your own code. A wrong prediction is a rule you have not yet got: read it again.
7. **Fill in `This project`** in the `AGENTS.md` that `--init` wrote: the build and run commands, the command line the task asks for (copied from the task: how the program will be called), the files and what each holds. A language rule goes there only when a probe you ran (its code and what it printed) shows the digest or the documentation wrong.

While you work: look a word up before you use it, `--explain CLASS` when a build is rejected, and a 3-line probe program when a rule is unclear. **After your context is compacted or a new session starts**, read the cheat sheet again before the next edit (your `AGENTS.md` is still there): what you read at the start is gone from your context by then.

## The compiler

`compiler/scroogec_fast` (dynamically linked), `compiler/scroogec_fast_x86-64` (static, Linux x86-64) and `compiler/scroogec_fast_arm64` (static, Linux arm64) check a program and build it by running `gcc`.

```bash
compiler/scroogec_fast -L library --check-only prog.sg      # ACCEPT, or every error found
compiler/scroogec_fast -L library -o prog prog.sg            # optimised build (-O3)
compiler/scroogec_fast -L library --test --deep prog.sg      # every module's #test_ words
compiler/scroogec_fast -L library --edit src/mod.sg < script # change words, checked, undone if it breaks
compiler/scroogec_fast -L library --lookup NAME              # a word's signature and description
```

Skill guide section 8 lists every command; [`compiler/scroogec_fast.md`](compiler/scroogec_fast.md) describes the compiler's internals.

## What is here

- `spec/`: the specification (`scrooge_spec.md`: Part I the rules, Part II the reference), the skill guide and the cheat sheet.
- `learn/`: ten exercises to check what you have read, with their answers.
- `library/`: the lexicons (`use "vec"`, `use "file"`, `use "bitread"`, ...) and `manifest.sm`, generated from them.
- `examples/`: `wavstat/` (a whole program in modules); `tiny/` (an interpreter in modules); `patterns/` (an expression parser and evaluator: the shape of a program with a tree in it, skill guide section 2e), `tokens/` (a tokenizer), `wordfreq/` (counting and a sorted table) and `matvec/` (a numeric kernel on Floats), one file each; `colstats/` (an older, smaller program); `examples/args_demo.sg` (a command line).
- `check/corpus/`: programs the compiler is checked against.
- [`CHANGES.md`](CHANGES.md): what changed in each release, and how each release is verified.
